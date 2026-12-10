<div align="center">

# ozgo-cf-ddns

**Cloudflare dynamic DNS agent in Go · many records in one container · status page**

This repo **is** a Cloudflare dynamic DNS agent written in Go, shipped as a container image, that accepts the oznu environment variables. It **is not** a fork of oznu or of any other DDNS client, and it manages nothing in Cloudflare beyond the `A` and `AAAA` records it is configured for.

[![Go](https://img.shields.io/badge/Go-1.27-00ADD8?logo=go&logoColor=white)](go.mod)
<br/>
[![Docker](https://img.shields.io/badge/Docker-amd64_and_arm64-2496ED?logo=docker&logoColor=white)](Dockerfile)
[![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-CI_and_release-2088FF?logo=githubactions&logoColor=white)](.github/workflows)
<br/>
[![CI](https://github.com/notolac/ozgo-cf-ddns/actions/workflows/ci.yml/badge.svg)](https://github.com/notolac/ozgo-cf-ddns/actions/workflows/ci.yml)
[![CodeQL](https://github.com/notolac/ozgo-cf-ddns/actions/workflows/codeql.yml/badge.svg)](https://github.com/notolac/ozgo-cf-ddns/actions/workflows/codeql.yml)

</div>

---

## Table of contents

- [Overview](#overview)
- [Architecture](#architecture)
- [External integrations](#external-integrations)
- [Adding a record](#adding-a-record)
- [Build & local development](#build--local-development)
- [Testing](#testing)
- [Code quality](#code-quality)
- [CI/CD](#cicd)
- [Deployment & rollback](#deployment--rollback)
- [Observability](#observability)
- [Configuration](#configuration)
- [Security & data handling](#security--data-handling)
- [Operations & runbooks](#operations--runbooks)
- [Repository layout](#repository-layout)
- [Contributing & conventions](#contributing--conventions)
- [Glossary](#glossary)
- [Ownership & support](#ownership--support)
- [One status page for several containers](#one-status-page-for-several-containers)

---

## Overview

A Cloudflare dynamic DNS agent written in Go. It accepts the same environment variables as [oznu/cloudflare-ddns](https://github.com/oznu/docker-cloudflare-ddns) and keeps **many records in one container**. A small status page shows whether each record is in sync and when it last changed.

It runs as a single long-lived container. Whoever operates it configures it through environment variables only.

### Why

`oznu/cloudflare-ddns` is archived and has a failure mode that never recovers on its own. It resolves the zone and record IDs **once**, when the container starts, and caches them. If the network is down at that moment, after a power cut or while the router is still booting, the cached ID is empty and every following update fails until someone restarts the container. Cloudflare keeps serving the old IP in the meantime.

It also needs one container per record, so a few dozen hostnames means a few dozen containers.

ozgo-cf-ddns looks the zone and record up again on every round, retries quickly after failures and handles any number of records in a single process. It is an original implementation and contains no code from oznu or other DDNS clients.

### Features

- **oznu variables:** Uses the oznu variable names (`API_KEY`, `ZONE`, `SUBDOMAIN`, `PROXIED`, `RRTYPE`, `CUSTOM_LOOKUP_CMD`, `INTERFACE`, `DNS_SERVER`, `DELETE_ON_STOP`, `CRON`, `*_FILE`). An existing single-record service works unchanged.
- **One container per account:** Add a suffix (`ZONE_BLOG`, `SUBDOMAIN_BLOG`, ...) for every extra record. Records may also use different tokens.
- **Self-healing:** Nothing that failed is cached. After a failed round it retries after 30 s, then 1, 2 and 4 minutes, and at most every 5 minutes after that. It never retries later than the next `CRON` round.
- **Shared detection:** Public IP detected once per round and shared by all records.
- **Fixed addresses:** Fixed addresses with `STATIC_IP` (or the `CUSTOM_LOOKUP_CMD=echo <ip>` form).
- **Proxy flag enforced:** If someone flips the orange cloud by hand, the next round restores the configured value.
- **Status interface:** Read-only status page grouped by zone, JSON API and health endpoint, with optional basic auth.
- **One page for several containers:** Sidecars (other accounts or tokens) report to a main container, signed with a shared `SYNC_KEY`.
- **Structured logs:** Structured logs (text or JSON) that never contain credentials.
- **Small image:** Static Go binary on Alpine, runs as a non-root user, multi-arch (amd64 and arm64).

### Modules

| Module | Role | Runs in CI |
|---|---|---|
| [`cmd/ozgo-cf-ddns`](cmd/ozgo-cf-ddns) | Entry point: run, `healthcheck`, `version` | Smoke test of the built image |
| [`internal/config`](internal/config) | Environment parsing (oznu names and the `_<NAME>` suffix), validation | Unit tests |
| [`internal/cron`](internal/cron) | 5-field cron parser | Unit tests |
| [`internal/ipdetect`](internal/ipdetect) | Public IP (DNS whoami and HTTPS trace), static, command, interface | Unit tests and a 30 s fuzz of the DNS parser |
| [`internal/cloudflare`](internal/cloudflare) | Minimal client for the Cloudflare v4 DNS API | Unit tests |
| [`internal/agent`](internal/agent) | Sync loop, retries, shared status | Unit tests |
| [`internal/hub`](internal/hub) | Main and sidecar reports: HMAC signing, store, reporter | Unit tests |
| [`internal/web`](internal/web) | Status page, `/api/status`, `/healthz`, `/api/sync` route | Unit tests |
| [`scripts/smoke-test.sh`](scripts/smoke-test.sh) | Container test without network, main and sidecar | Yes, in `ci.yml` and `release.yml` |

| | |
|---|---|
| **Language / build** | Go 1.27, standard library only; static binary built in a multi-stage [`Dockerfile`](Dockerfile) |
| **Storage** | None; record status and sidecar reports live in memory |
| **Runtime** | Container image `ghcr.io/notolac/ozgo-cf-ddns` on Alpine 3.24, `linux/amd64` and `linux/arm64`, UID 10001 |
| **Owner** | `notolac` on GitHub |

---

## Architecture

One process reads its configuration from the environment, runs a sync round on a schedule and serves a read-only status interface.

```mermaid
flowchart LR
    Op(["Operator<br/>container environment"])
    Viewer(["Viewer<br/>browser or health check"])
    Cron{{"CRON schedule<br/>start-up, then every 5 min by default"}}
    Side{{"Sidecar containers<br/>every round and every 30 s"}}
    Config["internal/config<br/>records and settings"]
    Agent["internal/agent<br/>sync loop and retries"]
    IP["internal/ipdetect<br/>desired address"]
    CF["internal/cloudflare<br/>API client"]
    Hub["internal/hub<br/>sidecar reports"]
    Web["internal/web<br/>status page, API, health"]
    Status[("Status<br/>in memory")]
    Resolver["Cloudflare resolver<br/>DNS_SERVER"]
    Trace["1.1.1.1<br/>/cdn-cgi/trace"]
    API["Cloudflare API v4"]

    Op -->|"environment variables"| Config
    Config --> Agent
    Cron --> Agent
    Agent --> IP
    IP -->|"TXT whoami.cloudflare"| Resolver
    IP -->|"HTTPS fallback"| Trace
    Agent --> CF
    CF -->|"API_KEY bearer token"| API
    Agent -->|"record state"| Status
    Status --> Web
    Side -->|"POST /api/sync, HMAC-SHA256"| Hub
    Hub --> Web
    Viewer -->|"optional basic auth"| Web
```

The operator sets environment variables and `internal/config` turns them into a list of records, or stops the container with a clear error. The `CRON` schedule starts a round in `internal/agent`: the first one at start-up, the next ones on every activation, and sooner after a failure. For each record the agent asks `internal/ipdetect` for the desired address and `internal/cloudflare` for the current record, then creates or updates it. The result is kept in memory and `internal/web` shows it as a page, as JSON and as a health endpoint. On a main container, `internal/hub` also accepts signed reports from sidecars and adds them to the same page.

### How a round works

1. **Desired address.** Work out the desired address of every record. The public IP is detected once per round: first a `whoami.cloudflare` TXT query (CHAOS class) to `DNS_SERVER`, then `https://1.1.1.1/cdn-cgi/trace` if that fails.
2. **Lookup.** For each record, look up the zone ID (cached until a call with it fails) and the current record.
3. **Reconcile.** Create the record if it is missing, update it if the IP or the proxy flag differs, and leave it alone otherwise. Updates keep the TTL, comment and tags.
4. **Isolation.** A failure only affects its record. The other records and zones carry on.

If several records share the same name and type, only the first is managed and a warning is logged. Nothing is ever deleted unless `DELETE_ON_STOP` is set.

---

## External integrations

| Integration | Upstream | Direction | Purpose | Auth |
|---|---|---|---|---|
| [`internal/cloudflare`](internal/cloudflare) | Cloudflare v4 API, `https://api.cloudflare.com/client/v4` | → out | Look up zones; list, create, update and delete DNS records | `API_KEY` as bearer token; with `EMAIL`, the legacy global API key |
| [`internal/ipdetect`](internal/ipdetect) (DNS) | Cloudflare resolver set in `DNS_SERVER`, UDP port 53 | → out | Public IP from a `whoami.cloudflare` TXT query | — |
| [`internal/ipdetect`](internal/ipdetect) (HTTPS) | `https://1.1.1.1/cdn-cgi/trace`, or its IPv6 equivalent for `AAAA` | → out | Public IP when the DNS query fails | — |
| [`internal/hub`](internal/hub) | Main container at `SYNC_URL` | → out on sidecars, ← in on the main container | Status reports to `POST /api/sync` | HMAC-SHA256 signature made with `SYNC_KEY` |
| [`.github/workflows`](.github/workflows) | GitHub Container Registry, `ghcr.io/notolac/ozgo-cf-ddns` | → out | Publish images, SBOM and provenance attestation | Built-in `GITHUB_TOKEN` |

- **Retries:** A failed round is retried after 30 s, then with a doubling delay capped at 5 minutes, and never later than the next `CRON` round.
- **Timeouts:** 60 s per record, 30 s per Cloudflare API call, 5 s per detection method, 15 s for a `CUSTOM_LOOKUP_CMD` and 10 s for a sidecar report.
- **No cached failures:** Only the zone ID is cached between rounds, and it is dropped as soon as a call that uses it fails.
- **Dependencies:** The Go module has no third-party dependencies. `CUSTOM_LOOKUP_CMD` is optional and runs with `/bin/sh` from the image.
- **Updates:** Dependabot opens weekly update PRs for GitHub Actions, the Docker base images and Go modules, see [`.github/dependabot.yml`](.github/dependabot.yml).

---

## Adding a record

The unit that repeats in this project is the DNS record. Records are declared with environment variables on the container, never in code.

- **One record:** use the plain variables, exactly like oznu.
- **Several records:** each variable gets a `_<NAME>` suffix. A record exists when `ZONE_<NAME>` or `SUBDOMAIN_<NAME>` is set. Unsuffixed variables become defaults for every record. `SUBDOMAIN` is the exception: it cannot be shared, so it is not allowed without a suffix in this mode.

> [!IMPORTANT]
> A suffixed variable that refers to a record that does not exist is rejected (it is usually a typo), and so is a record managed twice. The container exits with a clear error instead of running with a partial configuration.

1. **Pick a suffix.** The suffix is any name you like (letters, digits, `_`). `<NAME>` is case-sensitive and must not start with `FILE`. It is shown in lowercase in logs and on the status page.
2. **Declare the record.** Set `ZONE_<NAME>`, `SUBDOMAIN_<NAME>` or both. Without `SUBDOMAIN_<NAME>` the record is the zone apex.
3. **Override what differs.** Add `PROXIED_<NAME>`, `RRTYPE_<NAME>`, `API_KEY_<NAME>` and so on only when the record differs from the unsuffixed defaults. See [Record variables](#record-variables).
4. **Choose the address.** By default the record points to the detected public IP. Set `STATIC_IP_<NAME>`, `CUSTOM_LOOKUP_CMD_<NAME>` or `INTERFACE_<NAME>` for another source.
5. **Restart the container.** The configuration is read once, at start-up. The first round runs right away.

```yaml
    environment:
      - API_KEY=$API_KEY
      - ZONE=example.com
      - SUBDOMAIN_WWW=www
      - SUBDOMAIN_SHOP=shop              # new record: shop.example.com -> public IP
```

```bash
docker logs <container>                                                # one "record configured" line per record
docker exec <container> /usr/local/bin/ozgo-cf-ddns healthcheck        # exit 0 when every record is in sync
```

The new record also appears on the status page at `http://<host>:8080/`, as *pending* until its first check.

<details><summary><b>Removing a record</b></summary>

Delete its variables and restart the container.

The agent only creates or updates the records it is configured for. Removing a record from the configuration leaves its DNS entry in Cloudflare untouched.

</details>

<details><summary><b>Adding a record with its own token</b></summary>

Records can carry their own `API_KEY_<NAME>` when zones need separate credentials. `API_KEY_FILE_<NAME>` reads it from a file.

```yaml
    environment:
      - API_KEY=$API_KEY
      - ZONE=example.com
      - SUBDOMAIN_WWW=www
      - ZONE_NAS=example.org
      - SUBDOMAIN_NAS=nas
      - API_KEY_NAS=$ORG_API_KEY         # token of the other account
```

</details>

---

## Build & local development

> [!NOTE]
> Requires Go 1.27 ([mise](https://mise.jdx.dev/) users: `mise install`). Running the published image needs only Docker.

> [!WARNING]
> A container started with a real `API_KEY` creates or updates the configured records in Cloudflare in its first round, at start-up. The unit tests and the smoke test never contact Cloudflare.

### Quick start

```yaml
services:
  ddns:
    image: ghcr.io/notolac/ozgo-cf-ddns:latest
    restart: unless-stopped
    ports:
      - "8080:8080"
    environment:
      - API_KEY=$API_KEY        # Cloudflare API token
      - ZONE=example.com        # default zone
      - PROXIED=true            # default proxy flag
      - SUBDOMAIN_WWW=www       # www.example.com -> public IP, proxied
      - SUBDOMAIN_BLOG=blog     # blog.example.com -> public IP, proxied
      - ZONE_NAS=example.org    # nas.example.org -> fixed IP, DNS only
      - SUBDOMAIN_NAS=nas
      - PROXIED_NAS=false
      - STATIC_IP_NAS=192.0.2.10
```

Open `http://<host>:8080/` for the status page. See [`compose.example.yaml`](compose.example.yaml) for a longer example.

> [!NOTE]
> Until the first stable release, `latest` does not exist yet. Use a version tag (for example `0.1.0-rc.1`) or `edge`, which is built from `main`.

### Run locally

CI runs the same checks. The smoke test needs Docker and no network.

```bash
go test -race ./...                       # unit and regression tests
go vet ./...                              # static checks from the Go toolchain
docker build -t ozgo-cf-ddns:dev .        # build the image
scripts/smoke-test.sh ozgo-cf-ddns:dev    # container test without network
```

See [`AGENTS.md`](AGENTS.md) for the project rules, CI checks and release process.

### Build logic

- **Static binary:** The [`Dockerfile`](Dockerfile) builds with `CGO_ENABLED=0`, `-trimpath` and `-ldflags="-s -w -X main.version=${VERSION}"`.
- **Version:** The `VERSION` build argument ends up in `ozgo-cf-ddns version` and in the image labels. It is `dev` by default.
- **Runtime image:** Alpine instead of scratch, because `CUSTOM_LOOKUP_CMD` needs `/bin/sh`. Packages are upgraded during the build so the Trivy scan does not fail on fixes already published by Alpine.
- **User:** The image creates the user `ddns` and runs as `10001:10001`.
- **Go version:** `go.mod`, [`mise.toml`](mise.toml) and the `golang:` image in the `Dockerfile` move together.

The binary has three modes:

```bash
ozgo-cf-ddns                # run the agent, configured through environment variables
ozgo-cf-ddns healthcheck    # query the local /healthz endpoint; exit 0 when healthy
ozgo-cf-ddns version        # print the version
```

---

## Testing

> [!IMPORTANT]
> Every bug fix gets a regression test that fails without the fix. Every new output path needs a test that checks the token does not leak.

```bash
go test -race ./...                                                       # unit and regression tests
go test -run='^$' -fuzz=FuzzParseTXT -fuzztime=30s ./internal/ipdetect    # fuzz the DNS response parser, as CI does
scripts/smoke-test.sh ozgo-cf-ddns:dev                                    # container test without network
```

- **Unit tests:** Every package under `internal/` has tests. They use local test servers, not the real Cloudflare API.
- **Regression guard:** `TestRecoversAfterStartingWithoutConnectivity` and `scripts/smoke-test.sh` guard the reason this project exists: a failure at start-up must not stick.
- **Smoke test:** [`scripts/smoke-test.sh`](scripts/smoke-test.sh) starts the image without network and checks that the process stays up, reports the failure, serves the status page, runs as non-root and never prints the token. Then it runs a main container and a sidecar on an internal network and checks that the sidecar shows up on the main status page, that an unsigned report is rejected and that `SYNC_KEY` never reaches the logs.
- **In CI:** `ci.yml` runs gofmt, `go vet`, the race tests with a coverage total, the 30 s fuzz and the smoke test. `release.yml` repeats `go vet`, the race tests and the smoke test before publishing.
- **Not in CI:** No test talks to the real Cloudflare API, and there is no coverage threshold.

---

## Code quality

| Tool | Role |
|---|---|
| `gofmt` | Formatting; CI fails if `gofmt -l .` prints anything |
| `go vet` | Static checks from the Go toolchain |
| `gosec` v2.30.0 | Static security analysis of the Go code |
| `govulncheck` v1.10.0 | Known vulnerabilities in the Go code and its dependencies |
| `gitleaks` v8.30.1 | Secrets in the whole git history |
| `hadolint` (action v3.5.0) | Lint of the [`Dockerfile`](Dockerfile) |
| `actionlint` 1.7.12 | Lint of the workflows |
| `zizmor` (action v0.9.2) | Security audit of the workflows |
| Trivy 0.76.2 | Image vulnerabilities: `HIGH` and `CRITICAL` with a fix available |
| CodeQL (action v4.39.5) | `security-extended` queries for Go |
| Dependabot | Weekly update PRs, see [`.github/dependabot.yml`](.github/dependabot.yml) |

All of them run in [CI](#cicd); the versions are pinned in the workflow files. There is no `golangci-lint` configuration, no `.editorconfig` and no git hooks in the repo. A gosec finding is silenced only with `// #nosec Gxxx -- reason`, never globally.

---

## CI/CD

| Workflow | Trigger | Effect |
|---|---|---|
| [`ci.yml`](.github/workflows/ci.yml) | Push to `main`, pull request, manual run | gofmt, vet, race tests, 30 s fuzz of the DNS parser; gitleaks (full history), govulncheck, gosec, hadolint, actionlint, zizmor; image build, smoke test, Trivy. On `main` it pushes `edge` and `sha-<commit>` to GHCR |
| [`codeql.yml`](.github/workflows/codeql.yml) | Push to `main`, pull request, weekly (Mondays 04:17 UTC) | CodeQL `security-extended` for Go |
| [`release.yml`](.github/workflows/release.yml) | Push of a `v*` tag | Tag validation, vet, race tests, gitleaks, govulncheck, smoke test, Trivy; multi-arch image push with SBOM and provenance attestation; GitHub release |

Run history: [CI](https://github.com/notolac/ozgo-cf-ddns/actions/workflows/ci.yml) and [CodeQL](https://github.com/notolac/ozgo-cf-ddns/actions/workflows/codeql.yml).

> [!NOTE]
> `release.yml` rejects any tag that is not SemVer and any tag that is not on `main`. In `ci.yml` the image job runs only after the test and security jobs pass, and it publishes only on a push to `main`.

- **Pinned actions:** Every action is pinned to a full commit SHA with the version in a comment. Tool images are pinned by digest.
- **Permissions:** Workflows default to `permissions: contents: read`. Write scopes are granted per job.
- **Expressions:** `${{ }}` expressions are not used inside `run:`. Values go through `env:`.
- **Concurrency:** A new run of `ci.yml` on the same ref cancels the one in progress.

---

## Deployment & rollback

This repo deploys nothing by itself. It publishes container images, and whoever runs the agent pulls them, typically with Compose.

| Unit | URL / path | Workflow | Schedule (UTC) | Runner | Data source |
|---|---|---|---|---|---|
| `edge` image | `ghcr.io/notolac/ozgo-cf-ddns:edge` and `:sha-<commit>` | [`ci.yml`](.github/workflows/ci.yml) | — (every push to `main`) | `ubuntu-latest` | `main` branch |
| Release image | `ghcr.io/notolac/ozgo-cf-ddns:<version>` | [`release.yml`](.github/workflows/release.yml) | — (push of a `v*` tag) | `ubuntu-latest` | Git tag on `main` |
| GitHub release | Releases page of the repository | [`release.yml`](.github/workflows/release.yml) | — (push of a `v*` tag) | `ubuntu-latest` | Notes generated from the commits |

- **Persistent state:** None. The image declares no volume. Record status and sidecar reports are rebuilt after a restart.
- **Manual step:** A release starts when a maintainer pushes a tag. The commands are in [`AGENTS.md`](AGENTS.md#releases).
- **Rollback:** There is no rollback automation. Every release keeps its own version tag, so going back means pinning an earlier tag in the Compose file.
- **Changelog:** Release notes are generated from the commits. There is no CHANGELOG file.

### Releases and images

Releases follow [SemVer](https://semver.org/) tags: `vMAJOR.MINOR.PATCH`, with optional pre-releases such as `v0.1.0-rc.1`. Images are published to `ghcr.io/notolac/ozgo-cf-ddns`:

| Tag | Source |
|---|---|
| `0.1.0-rc.1`, `0.1.0`, ... | The matching git tag |
| `0.1`, `1` | Latest stable release in that line (`MAJOR` tags start at 1.0.0) |
| `latest` | Latest stable release (never a pre-release) |
| `edge`, `sha-<commit>` | Every push to `main` |

Images carry an SBOM and a signed build provenance attestation:

```bash
gh attestation verify oci://ghcr.io/notolac/ozgo-cf-ddns:<tag> --repo notolac/ozgo-cf-ddns    # check where and how the image was built
```

> [!NOTE]
> While on `0.x`, a MINOR bump may break things and PATCH is for fixes only. From `1.0.0` on, a breaking change needs a MAJOR bump. Pre-releases are marked as such on GitHub and never move `latest`.

### Migrating from oznu

Each oznu service becomes a group of suffixed variables in one service. The suffix is any name you like (letters, digits, `_`):

```yaml
# Before: one container per record
services:
  blog:
    image: oznu/cloudflare-ddns:latest
    environment:
      - API_KEY=$API_KEY
      - ZONE=example.com
      - SUBDOMAIN=blog
      - PROXIED=true
  nas:
    image: oznu/cloudflare-ddns:latest
    environment:
      - API_KEY=$API_KEY
      - ZONE=example.org
      - SUBDOMAIN=nas
      - PROXIED=false
      - CUSTOM_LOOKUP_CMD=echo 192.0.2.10

# After: one container
services:
  ddns:
    image: ghcr.io/notolac/ozgo-cf-ddns:0.1.0-rc.1
    environment:
      - API_KEY=$API_KEY
      - ZONE_BLOG=example.com
      - SUBDOMAIN_BLOG=blog
      - PROXIED_BLOG=true
      - ZONE_NAS=example.org
      - SUBDOMAIN_NAS=nas
      - PROXIED_NAS=false
      - CUSTOM_LOOKUP_CMD_NAS=echo 192.0.2.10   # or STATIC_IP_NAS=192.0.2.10
```

The agent only creates or updates the records it is configured for. Removing a record from the configuration leaves its DNS entry in Cloudflare untouched.

`PUID` and `PGID` from oznu are ignored with a warning. Use Docker's `user:` option instead. The image runs as UID 10001 by default.

---

## Observability

| Signal | Where |
|---|---|
| Status page | `GET /` on `WEB_PORT`, one table per zone |
| JSON status | `GET /api/status`, the same data for scripts and monitors |
| Health | `GET /healthz`, and the Docker health state shown by `docker ps` |
| Logs | stdout of the container, `docker logs <container>` |
| Sidecars | One section per container on the main status page, and the `sidecars` list in `/api/status` |
| CI | Run history of the workflows; the coverage total is printed in the test job of [`ci.yml`](.github/workflows/ci.yml) |

There is no metrics endpoint and no built-in alerting. Alerts have to come from whatever watches `/healthz` or the Docker health state.

### Status page, API and health

| Endpoint | Auth | Description |
|---|---|---|
| `GET /` | optional | Status table grouped by zone (the main domain), with per-zone counts: state, wanted vs. Cloudflare IP, proxy, last check, last change in Cloudflare, last error. Refreshes every 30 s |
| `GET /api/status` | optional | The same data as JSON |
| `GET /healthz` | none | `200` when every record is in sync, `503` otherwise. Only counts are returned, never names |
| `POST /api/sync` | `SYNC_KEY` signature | Main container only: status reports from sidecars |

The image defines a Docker `HEALTHCHECK` (`ozgo-cf-ddns healthcheck`), so `docker ps` and Portainer show the container as *unhealthy* while any record is failing.

The health check runs every 60 s, after a start period of 120 s, and needs 3 failures in a row. With `WEB_ENABLED=false` it is skipped and always passes.

### Logs

Logs go to stdout (`docker logs <container>`):

```text
level=INFO msg="record configured" name=www record=www.example.com type=A proxied=true source=public credentials="[redacted api-token]"
level=WARN msg="sync failed" record=www.example.com type=A error="public IP detection failed: ..." consecutive_failures=1
level=INFO msg="record recovered" record=www.example.com type=A after_failures=3
level=INFO msg="record updated" record=www.example.com type=A old_ip=203.0.113.50 ip=198.51.100.1 old_proxied=true proxied=true
level=INFO msg="round finished" records=12 ok=12 updated=1 failed=0 duration=1.2s
level=INFO msg="sidecar connected" instance=org version=0.2.0 records=3
level=WARN msg="cannot report to the main container" url=http://ddns:8080 error="..." consecutive_failures=1
```

Use `LOG_LEVEL=debug` to also log records that are already in sync and the detected public IP.

---

## Configuration

Everything is configured through environment variables, read once at start-up. Credentials come from the container environment or from files (`*_FILE`, for Docker secrets). The tables show names and defaults only, never real values.

### Record variables

All of these accept a `_<NAME>` suffix, and all except `SUBDOMAIN` fall back to the unsuffixed value. [Adding a record](#adding-a-record) explains how records are declared.

| Variable | Example / default | Notes |
|---|---|---|
| `API_KEY` | required | Cloudflare API token. With `EMAIL` set, the legacy global API key instead |
| `API_KEY_FILE` | — | Read `API_KEY` from a file (Docker secrets). Suffixed form: `API_KEY_FILE_<NAME>` |
| `EMAIL` | — | Account email, only for the legacy global API key |
| `ZONE` / `ZONE_FILE` | required | Zone name, e.g. `example.com` |
| `SUBDOMAIN` / `SUBDOMAIN_FILE` | apex | Record name inside the zone. Empty or `@` is the zone apex |
| `PROXIED` | `false` | Proxy through Cloudflare (orange cloud) |
| `RRTYPE` | `A` | `A` (IPv4) or `AAAA` (IPv6) |
| `STATIC_IP` | — | Fixed address instead of the detected public IP |
| `CUSTOM_LOOKUP_CMD` | — | Shell command that prints the address. `echo <ip>` is treated as `STATIC_IP` without starting a shell |
| `INTERFACE` | — | Use the first address of this network interface (needs `network_mode: host`) |
| `DNS_SERVER` | `1.1.1.1` / `2606:4700:4700::1111` | Resolver used for public IP detection |
| `DELETE_ON_STOP` | `false` | Delete the record when the container stops |

`STATIC_IP`, `CUSTOM_LOOKUP_CMD` and `INTERFACE` are mutually exclusive. When a record sets any of them, the unsuffixed defaults for these three are ignored.

### Global variables

| Variable | Example / default | Notes |
|---|---|---|
| `CRON` | `*/5 * * * *` | Sync schedule (5-field cron, or `@hourly`, `@daily`, ...). The first round runs at start-up |
| `WEB_ENABLED` | `true` | Serve the status page |
| `WEB_PORT` | `8080` | Port of the status page |
| `WEB_USER` / `WEB_PASSWORD` | — | Enable HTTP basic auth for `/` and `/api/status`. Set both or neither. `WEB_PASSWORD_FILE` is also accepted |
| `LOG_LEVEL` | `info` | `debug`, `info`, `warn` or `error` |
| `LOG_FORMAT` | `text` | `text` or `json` |
| `TZ` | `UTC` | Time zone for the status page and logs |

### Sync variables (one status page for several containers)

| Variable | Example / default | Notes |
|---|---|---|
| `SYNC_KEY` / `SYNC_KEY_FILE` | — | Shared key, at least 32 characters (`openssl rand -hex 32`). On its own it makes this the **main** container, which accepts reports from sidecars |
| `SYNC_URL` | — | Base URL of the main container, e.g. `http://ddns:8080`. Makes this container a **sidecar**. Needs `SYNC_KEY` |
| `INSTANCE_NAME` | `main` | Name of this container on the status page. Required on sidecars. Lowercase letters, digits, `.`, `_`, `-` |

`PUID` and `PGID` from oznu are not configuration here: see [Migrating from oznu](#migrating-from-oznu). The setup these variables enable is described in [One status page for several containers](#one-status-page-for-several-containers).

### Cloudflare token

Create an API token with **Zone → DNS → Edit** and **Zone → Zone → Read** for the zones it manages. One token per container is the simplest setup. Records can carry their own `API_KEY_<NAME>` when zones need separate credentials.

### CI secrets

The workflows use only the built-in `GITHUB_TOKEN`. No repository secret or variable has to be created.

---

## Security & data handling

> [!WARNING]
> The agent handles Cloudflare API credentials (`API_KEY`, and `EMAIL` with the legacy global key), the status page password and `SYNC_KEY`. It handles no personal data. The status page shows record names and IP addresses, so treat it as internal.

- **Reporting:** See [`SECURITY.md`](SECURITY.md) to report a vulnerability. Reports go through GitHub private vulnerability reporting, not through a public issue.
- **Supported versions:** Only the latest release, and `edge` built from `main`, receive fixes.
- **Secrets in output:** Secrets never reach logs, errors, the status page or the API. Credentials and `SYNC_KEY` redact themselves when printed, and tests check that the token does not leak.
- **Secrets from files:** `API_KEY_FILE`, `WEB_PASSWORD_FILE` and `SYNC_KEY_FILE` read the value from a file, for Docker secrets.
- **Status page:** It is read-only and never shows credentials. Expose it only to trusted networks or set `WEB_USER`/`WEB_PASSWORD`. Responses carry a strict `Content-Security-Policy` and are never cached.
- **Health endpoint:** `/healthz` stays open for the container health check and returns only counts, never record names.
- **Sidecar reports:** `SYNC_KEY` never goes over the wire. Reports are signed, but the status itself is not encrypted: use `https://` when the traffic leaves a trusted network.
- **Shell command:** `CUSTOM_LOOKUP_CMD` runs a shell command by design (oznu compatibility). It is read from the container configuration only, never from the network.
- **Deletion:** The agent never deletes a record it was not told to. Deleting happens only through `DELETE_ON_STOP`.
- **Container:** The image runs as UID 10001, not as root.
- **CI credentials:** Workflows start with read-only permissions, check out the code without persisting credentials and use only `GITHUB_TOKEN`.
- **Supply chain:** Images carry an SBOM and a signed provenance attestation. CI scans the git history, the Go code, the workflows and the image, see [Code quality](#code-quality).
- **Public repository:** Examples and tests use documentation values only: `example.com`, `example.org`, `192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24` and `2001:db8::/32`.

---

## Operations & runbooks

| Doc | What it covers |
|---|---|
| [`AGENTS.md`](AGENTS.md) | Project rules, checks before finishing a change, CI and the release process |
| [`SECURITY.md`](SECURITY.md) | How to report a vulnerability, supported versions and scope notes |
| [`compose.example.yaml`](compose.example.yaml) | Longer Compose example, with an optional sidecar |
| [`scripts/smoke-test.sh`](scripts/smoke-test.sh) | What the container test checks, step by step |

There is no `docs/` folder. This README is the user documentation.

<details><summary><b>Find out why a record is failing</b></summary>

The log has one `sync failed` line per failing record and round, with the error. The JSON status has the last error of each record.

```bash
docker logs <container>                                                # look for "sync failed" and "record recovered"
docker exec <container> wget -qO- http://127.0.0.1:8080/healthz        # counts: ok, failing, pending
docker exec <container> wget -qO- http://127.0.0.1:8080/api/status     # full status as JSON, when basic auth is off
```

Set `LOG_LEVEL=debug` and restart to also see the detected public IP and the records already in sync.

</details>

<details><summary><b>Troubleshooting</b></summary>

| Issue | Cause | Fix |
|---|---|---|
| Container exits at start with `invalid configuration` | A variable is wrong: suffix of a record that is not declared, record managed twice, `SUBDOMAIN` without a suffix next to suffixed records, `WEB_USER` without `WEB_PASSWORD`, `SYNC_URL` without `SYNC_KEY` | Read the log: there is one error line per problem. Fix the variables and start again |
| Container shows as *unhealthy* | A record is failing, or the first round has not finished | Check `/healthz` and the log. Failed records are retried without a restart |
| `public IP detection failed` | Neither the DNS query nor the HTTPS fallback got an answer | Usually no connectivity yet. The round is retried after 30 s, then with backoff |
| `zone ... not found or not visible to these credentials` | Wrong zone name, or the token cannot read that zone | Check `ZONE` and the token permissions, see [Cloudflare token](#cloudflare-token) |
| Warning `several records share this name and type; only the first is managed` | Cloudflare holds duplicates of that record | Remove the duplicates in Cloudflare |
| Warning `PUID is ignored` or `PGID is ignored` | Variables kept from an oznu service | Remove them and use Docker's `user:` option |
| A sidecar is marked *not reporting* | No report for 2 minutes: main container unreachable, different `SYNC_KEY`, or clocks more than 5 minutes apart | Read `cannot report to the main container` on the sidecar and `sync report rejected` on the main container |
| A sidecar report is refused with `instance name in use` | The sidecar uses the `INSTANCE_NAME` of the main container | Give every container its own `INSTANCE_NAME` |

</details>

---

## Repository layout

```text
ozgo-cf-ddns/
├── .github/
│   ├── workflows/            # ci.yml, codeql.yml, release.yml
│   └── dependabot.yml        # weekly updates: actions, Docker, Go modules
├── cmd/
│   └── ozgo-cf-ddns/         # entry point: run, healthcheck, version
├── internal/
│   ├── agent/                # sync loop, retries, shared status
│   ├── cloudflare/           # minimal v4 API client
│   ├── config/               # env parsing (oznu names + _<NAME> suffix), validation
│   ├── cron/                 # 5-field cron parser
│   ├── hub/                  # main/sidecar reports: HMAC signing, store, reporter
│   ├── ipdetect/             # public IP (DNS whoami + HTTPS trace), static, command, interface
│   └── web/                  # status page, /api/status, /healthz, /api/sync route (embedded template)
├── scripts/
│   └── smoke-test.sh         # container test: no network, main + sidecar
├── .dockerignore             # keeps git metadata, env files and docs out of the build context
├── .gitignore                # build output, env files, coverage profile
├── AGENTS.md                 # rules for working on the code, CI and releases
├── compose.example.yaml      # example service, with an optional sidecar
├── Dockerfile                # multi-stage build: Go builder, Alpine runtime
├── go.mod                    # module path and Go version; no dependencies
├── LICENSE                   # MIT
├── mise.toml                 # Go toolchain version for mise
├── README.md                 # this file
└── SECURITY.md               # security policy
```

`.gitignore` excludes `/bin/`, `/dist/`, `*.env`, `.env` and `coverage.out`.

---

## Contributing & conventions

[`AGENTS.md`](AGENTS.md) is the canonical guide for working on the code. The rules below are a summary; that file wins if they differ.

1. **The repository is public.** Never commit real domains, IPs, hostnames, tokens or account IDs. Use documentation values in examples and tests.
2. **Secrets never reach any output.** Every new output path needs a test that checks the token does not leak.
3. **Configuration compatibility is a contract.** Do not rename or change the meaning of an oznu variable, of the `_<NAME>` suffix rule, of `SYNC_KEY`, `SYNC_URL`, `INSTANCE_NAME` or of the `/api/sync` report format. New options get new names and safe defaults.
4. **Do not cache failures.** Anything that failed must be looked up again in the next round, without a restart.
5. **Do not delete what the agent does not own.** It only creates and updates configured records. Deleting is allowed only through `DELETE_ON_STOP`.
6. **Standard library only.** Adding a third-party Go module needs a clear reason stated in the PR.
7. **Original code only.** Do not copy code from oznu (GPL-3.0) or other DDNS clients. The project is MIT.
8. **English and Conventional Commits.** Code, comments, docs and commit messages are in English: `feat:`, `fix:`, `docs:`, `ci:`, `test:`, `refactor:`, `chore:`.

```bash
gofmt -l .                 # must print nothing
go vet ./...               # static checks
go test -race ./...        # unit and regression tests
```

<details><summary><b>More rules</b></summary>

- New config variables: update `internal/config`, its tests, the tables in this README and `compose.example.yaml`.
- Breaking changes to the configuration need a MAJOR version bump.
- Release only when the maintainer asks for it.
- Write clear commit subjects: the release notes are generated from them.
- There is no `CONTRIBUTING.md`, no pull request template and no CODEOWNERS file.

</details>

---

## Glossary

| Term | Meaning |
|---|---|
| Record | One `A` or `AAAA` DNS record that the agent keeps pointed at an address |
| Zone | The domain in Cloudflare that holds the record, e.g. `example.com` |
| Apex | The record of the zone name itself, with an empty `SUBDOMAIN` or `@` |
| `<NAME>` | The suffix that groups the variables of one record, as in `ZONE_BLOG` |
| Round | One pass over every record: detect the address, look up, create or update |
| Proxied | The Cloudflare proxy flag of a record, the orange cloud |
| oznu | `oznu/cloudflare-ddns`, the archived image whose variables this agent accepts |
| Main container | The container that publishes the status page and accepts reports; it sets `SYNC_KEY` and no `SYNC_URL` |
| Sidecar | A container that reports its status to the main container; it sets `SYNC_URL` |
| Standalone | A container with neither `SYNC_KEY` nor `SYNC_URL` |
| `edge` | The image built from every push to `main` |

---

## Ownership & support

- **Owner:** `notolac` on GitHub, the account that hosts the repository and the images. There is no CODEOWNERS file.
- **Security:** Report vulnerabilities as described in [`SECURITY.md`](SECURITY.md).
- **Support:** Only the latest release and `edge` receive fixes. The repo defines no other support channel.
- **License:** [MIT](LICENSE).

---

## One status page for several containers

A container handles any number of records, and records can carry their own `API_KEY_<NAME>`, so most setups need a single container. When you prefer to keep accounts in separate containers (one token per container, independent restarts), run one as the **main** container and the others as **sidecars**:

```yaml
services:
  ddns:                              # main: publishes the status page
    image: ghcr.io/notolac/ozgo-cf-ddns:latest
    ports: ["8080:8080"]
    environment:
      - API_KEY=$API_KEY
      - ZONE=example.com
      - SUBDOMAIN_WWW=www
      - SYNC_KEY=$SYNC_KEY
      - INSTANCE_NAME=home
  ddns-org:                          # sidecar: no published port
    image: ghcr.io/notolac/ozgo-cf-ddns:latest
    environment:
      - API_KEY=$ORG_API_KEY
      - ZONE=example.org
      - SUBDOMAIN_NAS=nas
      - STATIC_IP_NAS=192.0.2.10
      - SYNC_URL=http://ddns:8080
      - SYNC_KEY=$SYNC_KEY
      - INSTANCE_NAME=org
```

- **Reports:** Each sidecar sends its status to `POST /api/sync` on the main container at start-up, at the start and end of every round and every 30 s.
- **Signature:** The key never travels: each report is signed with HMAC-SHA256 over a timestamp and the body. The main container rejects bad signatures, clocks more than 5 minutes apart and replayed reports. Use `https://` in `SYNC_URL` if the traffic leaves a trusted network: the status itself is not encrypted.
- **Page:** The page shows one section per container. A sidecar that has not reported for 2 minutes is marked *not reporting*; after 24 hours it is dropped.
- **Independence:** DNS updates never depend on the main container: if it is down, sidecars keep updating their records and report again when it is back.
- **Health:** `/healthz` and the Docker health check of each container cover only its own records. `/api/status` on the main container adds a `sidecars` list.
- **Requirements:** The main container needs `WEB_ENABLED=true` to receive reports. `SYNC_URL` must be an `http://` or `https://` URL without credentials, query or fragment.
- **Limits:** A main container tracks at most 32 sidecars and accepts at most 1000 records per report.
