# Changelog

## Unreleased

### Breaking changes

* `METRICS_ADDR` now defaults to `127.0.0.1:9090` (was `:9090`). Set `METRICS_ADDR=:9090` (or an interface address) on the bollard container to let Prometheus scrape it. The image healthcheck is unaffected.
* The state store gains a migration that replaces the unique `container_id` constraint with `(instance_tag, container_id, hostname)`, and adds `target`, `drain_until` and `instance_tag` columns. Existing rows are preserved. After upgrading, downgrading to 0.7.x is not supported against the same database; back it up first.
* The Go APIs `store.NewStore`, `store.Store` and `docker.ParseLabels` changed. They are internal packages, so this affects only forks.

### Features

* **CNAME and AAAA records** via `dns.bollard/record-type`, with `dns.bollard/target` for CNAME and IPv6 inference for AAAA.
* **Several hostnames per container**: `dns.bollard/hostname` accepts a comma-separated list, one record and one ownership row each.
* **Network-aware addresses**: `dns.bollard/network` publishes the container's own address on a Docker network, and a container's only macvlan or ipvlan network is used automatically.
* **Traefik label inference** (`INFER_TRAEFIK_HOSTS=true`): hostnames from `traefik.http.routers.*.rule` for containers without a `dns.bollard/hostname` label. The `Host()` parser now lives in `internal/dnsname` and is shared with the plugin.
* **Stop drain** (`STOP_DRAIN`): keep a stopped container's record with a short TTL, and let a restarted container take it over with one update.
* **Dry run** (`DRY_RUN=true`): log creates, updates and deletes against an in-memory overlay of UniFi and the store.
* **Instance tag** (`BOLLARD_INSTANCE_TAG`): several instances can share a database and a controller without deleting each other's records.
* **`UNIFI_API_KEY_FILE`** for Docker secrets.
* `internal/unifi` gains `RecordUpdater` (modern and legacy `PUT`), AAAA and CNAME create/list, and `HTTPError`/`IsRejection`.

### Security

* CI runs `gofmt`, `go vet`, `golangci-lint` and `govulncheck`, and scans the daemon image with Trivy. The release workflow scans the published image and fails on fixed `HIGH`/`CRITICAL` findings.
* Release binaries and `CHECKSUMS.sha256` are signed with keyless Cosign (`<file>.sigstore.json`), alongside the already signed image.
* `/metrics` and `/healthz` bind to loopback by default.

### Bug Fixes

* Mask Postgres DSN passwords, including query credentials, in logs.
* Exclude local credentials and Git history from container build contexts.
* Retry failed DNS deletion during reconciliation, keep one owner per hostname during adoption, and release idle UniFi connections on shutdown and initialization failure.
* Validate hostnames and preserve records already occupying them. Adoption skips disabled, non-A, and ambiguous records.
* Daemon: refuse to create or adopt records for names it depends on: the UniFi, Postgres and `DOCKER_HOST` hosts, `localhost`, and Docker's host aliases.
* Exit non-zero and log `docker event stream error` whenever the Docker event stream ends while the daemon is running, including when the error lost a race with the closed event channel.
* Warn at startup when UniFi TLS verification is disabled, and report `unifi_tls_verify` correctly when `UNIFI_CA_CERT` is set.
* Defer orphan cleanup and stopped-container deletes by one tick when the UniFi or container list is unexpectedly empty, and bound UniFi pagination (100,000 records, 60 s per listing).
* Roll back an unowned UniFi record on a context that survives shutdown, and log a failed rollback.
* Plugin: make concurrent `Stop` calls clean up once, and track a record whose create committed but reported an error so `Stop` deletes it.
* Daemon: when a create fails ambiguously (timeout, lost response, 5xx), claim the single matching UniFi record so it is owned and deleted on stop. A 4xx never triggers a claim; the plugin follows the same rule, so a replica that loses a 409 race no longer deletes the winner's record on `Stop`.
* Plugin: refuse to create records for the UniFi host, the Traefik API host, `localhost` and Docker's host aliases, matching the daemon.
* Reject UniFi list responses without a record list, treat HTTP 202 deletes as unfinished, and never adopt a policy whose wire type is literally `A`.
* Retry transient UniFi startup failures and probe health on host-qualified metrics addresses.
* Serialize Traefik plugin writes within a shared runtime. Separate plugin aliases and replicas still need one configured writer per site/domain scope.

### Operational improvements

* Record UniFi request, latency, and API selection metrics.
* Stamp the build version in release binaries and images; expose it with `-version`.
* Build and smoke-test the daemon image in CI against Docker and a simulated UniFi API.

## [0.8.1](https://github.com/j0sh3rs/bollard/compare/v0.8.0...v0.8.1) (2026-12-07)


### Chores

* **deps:** Update ghcr.io/j0sh3rs/bollard Docker tag to v0.8.0 ([#40](https://github.com/j0sh3rs/bollard/issues/40)) ([5d1f01c](https://github.com/j0sh3rs/bollard/commit/5d1f01c1fe06b30fe1d2c30c087d118d9a0524c9))
* **deps:** Update go module modernc.org/sqlite to v1.64.0 ([#42](https://github.com/j0sh3rs/bollard/issues/42)) ([856299e](https://github.com/j0sh3rs/bollard/commit/856299ecfe2a01c1f50328b56a66b1bf702c7cc9))

## [0.8.0](https://github.com/j0sh3rs/bollard/compare/v0.7.2...v0.8.0) (2026-11-27)


### Features

* 0.8.0 P0/P1 roadmap work (records, operations, security scans) ([#39](https://github.com/j0sh3rs/bollard/issues/39)) ([b71897c](https://github.com/j0sh3rs/bollard/commit/b71897c4617eb9eab7ece831174a88475a160fa5))
* **traefik:** Add record deletions to clean up upon traefik shutdown ([#36](https://github.com/j0sh3rs/bollard/issues/36)) ([bc6bc53](https://github.com/j0sh3rs/bollard/commit/bc6bc53437354a2ee44e193f802d5f82474500c2))


### Bug Fixes

* harden event stream exit, empty-list guards, create recovery and plugin cleanup ([#38](https://github.com/j0sh3rs/bollard/issues/38)) ([24e8ea9](https://github.com/j0sh3rs/bollard/commit/24e8ea9d8090012a34bf650a92c9f4475f6cfe93))


### Chores

* **deps:** Update sigstore/cosign-installer action to v4.1.4 ([#35](https://github.com/j0sh3rs/bollard/issues/35)) ([ade6f76](https://github.com/j0sh3rs/bollard/commit/ade6f76e98316770103b2744103d9ce8d167418a))

## [0.7.2](https://github.com/j0sh3rs/bollard/compare/v0.7.1...v0.7.2) (2026-11-25)


### Bug Fixes

* release DNS ownership, daemon operations, and delivery hardening ([#34](https://github.com/j0sh3rs/bollard/issues/34)) ([d2a0687](https://github.com/j0sh3rs/bollard/commit/d2a0687661d112de39229dc5527bd3350d4ce435))


### Chores

* **deps:** Update all dependencies ([#32](https://github.com/j0sh3rs/bollard/issues/32)) ([d3dccda](https://github.com/j0sh3rs/bollard/commit/d3dccda4177198d05782e123cb7cf9d11e713d55))
* **deps:** Update golang:1.27-alpine Docker digest to 70bd7dd ([#30](https://github.com/j0sh3rs/bollard/issues/30)) ([99b2fbf](https://github.com/j0sh3rs/bollard/commit/99b2fbf4e70477ab2b6f9e9bbe6a5aa01b421fe5))
* **deps:** Update postgres Docker tag to v19 ([#33](https://github.com/j0sh3rs/bollard/issues/33)) ([e07c17c](https://github.com/j0sh3rs/bollard/commit/e07c17c331d3fe91cdf2db0490808ba098ba5f54))

## [0.7.1](https://github.com/j0sh3rs/bollard/compare/v0.7.0...v0.7.1) (2026-11-16)


### Bug Fixes

* harden plugin collision handling, site resolution, docs and examples ([e8b163a](https://github.com/j0sh3rs/bollard/commit/e8b163afe2d90bd197b3c7f03750a58cc61a0dd9))

## [0.7.0](https://github.com/j0sh3rs/bollard/compare/v0.6.1...v0.7.0) (2026-11-15)


### Features

* add Traefik UniFi DNS provider plugin ([9e01dd1](https://github.com/j0sh3rs/bollard/commit/9e01dd1d57e0159a54fdae590dafa6eb3d4c7150))


### Bug Fixes

* isolate Docker container ID from image pull logs ([4b0cb96](https://github.com/j0sh3rs/bollard/commit/4b0cb96ed77b4c6c5d2b02240d9fc5dceb88be62))

## [0.6.1](https://github.com/j0sh3rs/bollard/compare/v0.6.0...v0.6.1) (2026-11-15)


### Chores

* **deps:** Update all dependencies ([#16](https://github.com/j0sh3rs/bollard/issues/16)) ([acb3f5b](https://github.com/j0sh3rs/bollard/commit/acb3f5bce8561f85453840f77b8e6f749cb5deac))
* **deps:** Update all dependencies ([#22](https://github.com/j0sh3rs/bollard/issues/22)) ([024c89c](https://github.com/j0sh3rs/bollard/commit/024c89c604bd2363a700e30ba3785c56056968d6))
* **deps:** Update all dependencies ([#24](https://github.com/j0sh3rs/bollard/issues/24)) ([e22158a](https://github.com/j0sh3rs/bollard/commit/e22158a353e438c9eb776e0d06c0426b66df2dba))
* **deps:** Update go module github.com/jackc/pgx/v5 to v5.13.0 ([#27](https://github.com/j0sh3rs/bollard/issues/27)) ([2a7decb](https://github.com/j0sh3rs/bollard/commit/2a7decb4d4f68b0d53a6965e12516797f91de6f9))
* **deps:** Update go module modernc.org/sqlite to v1.61.0 ([#20](https://github.com/j0sh3rs/bollard/issues/20)) ([5d487ec](https://github.com/j0sh3rs/bollard/commit/5d487ecaccfda2641021f268d74c884094192212))
* **deps:** Update golang Docker tag to v1.27 ([#17](https://github.com/j0sh3rs/bollard/issues/17)) ([3c02929](https://github.com/j0sh3rs/bollard/commit/3c02929b873f9bfe99f17b5595b7ae327d7bba17))
* **deps:** Update golang:1.27-alpine Docker digest to b8c9b82 ([#19](https://github.com/j0sh3rs/bollard/issues/19)) ([c84cc1b](https://github.com/j0sh3rs/bollard/commit/c84cc1b781b5a0253bf16acc8a1da8b2486fbe47))
* **deps:** Update golang:1.27-alpine Docker digest to d200d2d ([#21](https://github.com/j0sh3rs/bollard/issues/21)) ([0d5b87b](https://github.com/j0sh3rs/bollard/commit/0d5b87b66dcf81b02ca7598ffe3638ed4dc235cc))
* **deps:** Update golang:1.27-alpine Docker digest to eb61c38 ([#26](https://github.com/j0sh3rs/bollard/issues/26)) ([2363a42](https://github.com/j0sh3rs/bollard/commit/2363a4215f0aa8e1efa0cff12c07de81b87eb681))
* **deps:** Update golang:1.27-alpine Docker digest to fa3d596 ([#23](https://github.com/j0sh3rs/bollard/issues/23)) ([d7e02de](https://github.com/j0sh3rs/bollard/commit/d7e02dee2d5f37658a5e46d11e1c608ca868fc6b))
* **deps:** Update major updates ([#18](https://github.com/j0sh3rs/bollard/issues/18)) ([3d3934b](https://github.com/j0sh3rs/bollard/commit/3d3934bbd6f4628c0b2730b91b514efa06c7073b))
* **deps:** Update module go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracehttp to v1.45.0 [SECURITY] ([#12](https://github.com/j0sh3rs/bollard/issues/12)) ([e28254d](https://github.com/j0sh3rs/bollard/commit/e28254d8827e7288f76f4645d5e73ed2601bb341))
* **deps:** Update module go.opentelemetry.io/otel/trace to v1.47.0 [SECURITY] ([#25](https://github.com/j0sh3rs/bollard/issues/25)) ([9bb2500](https://github.com/j0sh3rs/bollard/commit/9bb2500419a21c72df927b0dab65a0a94739ec14))
* **deps:** Update module golang.org/x/text to v0.41.0 [SECURITY] ([#13](https://github.com/j0sh3rs/bollard/issues/13)) ([4df74cc](https://github.com/j0sh3rs/bollard/commit/4df74ccdeecdbaefd3888d03a07ac9d73e9a0e1f))

## [0.6.0](https://github.com/j0sh3rs/bollard/compare/v0.5.2...v0.6.0) (2026-06-26)


### Features

* emit startup banner with build info, config synopsis, and store record count ([d7f39a3](https://github.com/j0sh3rs/bollard/commit/d7f39a31880f34cf041ec36a03f2315a0ce17b01))

## [0.5.2](https://github.com/j0sh3rs/bollard/compare/v0.5.1...v0.5.2) (2026-06-26)


### Bug Fixes

* filter Docker bridge interfaces from IP inference, log container name with short ID and hostname on failures ([8e8433f](https://github.com/j0sh3rs/bollard/commit/8e8433fa1a24960cf217ed7069e65580da1176c6))

## [0.5.1](https://github.com/j0sh3rs/bollard/compare/v0.5.0...v0.5.1) (2026-06-26)


### Bug Fixes

* legacy UniFi API returns raw array and single object, not envelope ([043781e](https://github.com/j0sh3rs/bollard/commit/043781ef0030ced06db416b627e34d0f42c4df51))


### Chores

* add ip-override to dev test-app label for multi-NIC hosts ([62781a8](https://github.com/j0sh3rs/bollard/commit/62781a8725c54f6b539fcd576e78c0d1f4152fff))
* add local dev compose with labeled test container and env example ([e595987](https://github.com/j0sh3rs/bollard/commit/e5959870f2c5a24747eeac180c7ea793745c2359))

## [0.5.0](https://github.com/j0sh3rs/bollard/compare/v0.4.0...v0.5.0) (2026-06-26)


### Features

* add --healthcheck flag and Dockerfile HEALTHCHECK directive ([d1f905d](https://github.com/j0sh3rs/bollard/commit/d1f905d8410df3496f9b689de40d28ca9f28b2c7))


### Bug Fixes

* remove USER 65534 — breaks volume writes on host-mounted paths ([183614d](https://github.com/j0sh3rs/bollard/commit/183614d8ad4ee59eeb115c21242543deb5814bd6))


### Documentation

* add roadmap with phased feature backlog and open questions ([31889a9](https://github.com/j0sh3rs/bollard/commit/31889a9641f57ed5b7abbaa424ad5f6e75b03dc3))

## [0.4.0](https://github.com/j0sh3rs/bollard/compare/v0.3.0...v0.4.0) (2026-06-26)


### Features

* **dep:** Bump all deps to latest ([f0a1c7f](https://github.com/j0sh3rs/bollard/commit/f0a1c7f440bf3590720c85810d514479cca3b001))
* expose Prometheus metrics and /healthz endpoint ([9cd1ba2](https://github.com/j0sh3rs/bollard/commit/9cd1ba2a2fba590579f42d00b63fab6cd8c8c93f))


### Documentation

* add comprehensive monitoring reference with alerting rules and examples ([c35d965](https://github.com/j0sh3rs/bollard/commit/c35d965cc1b1304a16a6441b3435edd1105dfa8a))

## [0.3.0](https://github.com/j0sh3rs/bollard/compare/v0.2.2...v0.3.0) (2026-06-26)


### Features

* add PostgreSQL store backend with migrations and tests ([607f233](https://github.com/j0sh3rs/bollard/commit/607f2337f20df09104e439915177e750860f030a))

## [0.2.2](https://github.com/j0sh3rs/bollard/compare/v0.2.1...v0.2.2) (2026-06-26)


### Documentation

* add comprehensive documentation and examples ([14fe926](https://github.com/j0sh3rs/bollard/commit/14fe926cd440e5b6b76b6843a795e3ca7e006d10))


### Chores

* add renovate config with weekly binpacking and automerge ([f99e2d9](https://github.com/j0sh3rs/bollard/commit/f99e2d98b67b38f7e86f962d1b61c50988f01fe6))

## [0.2.1](https://github.com/j0sh3rs/bollard/compare/v0.2.0...v0.2.1) (2026-06-26)


### Chores

* harden Dockerfile and release pipeline with SBOM, provenance, signing ([1458149](https://github.com/j0sh3rs/bollard/commit/1458149559d294d99503c3d17357d9bc4fb6b517))

## [0.2.0](https://github.com/j0sh3rs/bollard/compare/v0.1.0...v0.2.0) (2026-06-26)


### Features

* add Docker event watcher ([c44bc37](https://github.com/j0sh3rs/bollard/commit/c44bc37e7e1db55ec63cc632b814f9431d00628c))
* add label parser and host IP resolver ([d9fa72e](https://github.com/j0sh3rs/bollard/commit/d9fa72e3b8b580036a12c619a3872c55caa5fd91))
* add main entrypoint with adopt flag and graceful shutdown ([b236de3](https://github.com/j0sh3rs/bollard/commit/b236de3be96055afdc640810f82c2f1eb1b46c5d))
* add module scaffold and config package ([fdeeb4e](https://github.com/j0sh3rs/bollard/commit/fdeeb4efbfb705cb2b61802e1f87bed76fb8e4f7))
* add reconciler with event handling, reconcile loop, and adopt ([d437a10](https://github.com/j0sh3rs/bollard/commit/d437a106c477e4b5bcd4771f4814524541a08258))
* add store interface and SQLite backend with migrations ([a87d1aa](https://github.com/j0sh3rs/bollard/commit/a87d1aad12b6b4b6ded8ac76fc619af7e8a35a99))
* add structured logging package (logfmt/json) ([2929e93](https://github.com/j0sh3rs/bollard/commit/2929e938a328bb4f000724fdcab72ef1a842e758))
* add UniFi DNS provider (modern + legacy API) ([b49a1e4](https://github.com/j0sh3rs/bollard/commit/b49a1e48adbe5b5371e2379e310960e3d7cbdd87))


### Bug Fixes

* add tint dependency and make config test hermetic ([a4f27aa](https://github.com/j0sh3rs/bollard/commit/a4f27aa2cfb2974c88b4d5e63a9d96ce52c49680))
* assign record-type label value to spec and pin go version ([851ddb2](https://github.com/j0sh3rs/bollard/commit/851ddb2f4838a8e34b1f1f9875ee610ac46a9029))
* complete reconcile loop, add Dockerfile and CI workflow ([67b625f](https://github.com/j0sh3rs/bollard/commit/67b625f178100f92fbd78c6b98a9f4cb77fc218f))
* correct go version, propagate time parse errors, atomic delete, remove unfalsifiable test ([657503f](https://github.com/j0sh3rs/bollard/commit/657503fee70f07da7d781b07a4d17f4d4321ba1c))
* pin go 1.23 after docker SDK dependency addition ([db5dcc1](https://github.com/j0sh3rs/bollard/commit/db5dcc1aca14a1a7e4ea9a6af81bd1a0036b3bf4))
* pin go 1.23 and wrap legacy create response error ([d5abc56](https://github.com/j0sh3rs/bollard/commit/d5abc5609d2093d8ffee93102e25f4c5e2f886bf))
* set go directive to 1.23 in go.mod ([a5483f7](https://github.com/j0sh3rs/bollard/commit/a5483f7c8a8ccb1e1fdaac10151b61642e5bc73c))
* skip IP inference when hostIP already set in reconciler ([07bbc12](https://github.com/j0sh3rs/bollard/commit/07bbc12495c858f306d4f616a9c6a96f2f4217b5))
* wrap handleStop error and protect hostIP with sync.Once ([bdb2db5](https://github.com/j0sh3rs/bollard/commit/bdb2db5b6195ad61ee09a721a582efad31167d57))


### Documentation

* add initial scoping document ([4b8e219](https://github.com/j0sh3rs/bollard/commit/4b8e2196435df68a068b325a39bee46c467b94dd))
* add MVP implementation plan ([094f28b](https://github.com/j0sh3rs/bollard/commit/094f28bb7b880f6b1774cfe4a91985e130a2ed2f))
* add README and docker compose example ([76d3ac8](https://github.com/j0sh3rs/bollard/commit/76d3ac8b2bc8dcde21bba7bdb2608018c267ae92))
* resolve open questions in scoping document ([1d7a1c7](https://github.com/j0sh3rs/bollard/commit/1d7a1c746e72efecdebd34ed085eb81ebc25686e))
