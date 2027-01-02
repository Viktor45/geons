# geons AI Agent Guide

## What this is
`geons` is a single-file Go DNS server (`main.go`, module `geons`, flat `package main` at the repo root — do not restructure into `cmd/`). It answers TXT queries of the form `<ip><zone>` (e.g. `8.8.8.8.geons`) from MaxMind GeoLite2/GeoIP2 databases, one zone per suffix (`.geons` Country, `.geocity` City, `.asn` ASN). Libraries: `codeberg.org/miekg/dns` (+ its `rdata` package), `github.com/oschwald/geoip2-golang/v2`, `gopkg.in/yaml.v3`.

## Layout
- `main.go` — everything: config load/reload, DNS handler, reflection-based field extraction, shutdown. `main_test.go` — pure unit tests of `extractField`/`isAllowed` (no `.mmdb`, network, or running server needed).
- `data/config.yaml` — tracked example config; `data/*.mmdb` next to it are gitignored (download from MaxMind).
- `examples/` — client snippets in 8 languages; `examples/go` is a separate `package main` covered by `go test ./...`.
- `README.md` — user-facing config reference; keep it in sync with `data/config.yaml`.
- `Dockerfile` (multi-stage → `scratch`, binary `/app/geons`, `GEONS_CONFIG=/data/config.yaml`, `5300/udp`), `compose.yaml`, `geons.container` (Podman quadlet).
- `.golangci.yml`, `.goreleaser.yaml`, `.github/workflows/{test,container,release}.yml`, `.github/instructions/go.instructions.md` (the Go style guide to follow).

## Commands
- `go test ./...` · `go vet ./...` · `go build .` (writes `./geons`; `go build ./geons` is invalid) — the same three steps CI runs.
- `go run main.go` — needs `data/config.yaml` and the `.mmdb` files; listens on `127.0.0.1:5300/udp`.
- `gofmt -l .` · `golangci-lint run` — configured (`revive`, `bodyclose`) but not enforced in CI.
- `dig +short TXT 8.8.8.8.geons @127.0.0.1 -p 5300` (also `.geocity`, `.asn`).

## Runtime rules (preserve)
- Config: `$GEONS_CONFIG` else `./data/config.yaml`; relative `database.path` resolves against the config file's directory. UDP only. `server.port` is required, `bind_address` defaults to `127.0.0.1`, `database.type` is `country`/`city`/`asn`, at least one zone is required.
- Zone `name` is normalised to a leading dot and matched by suffix against the lower-cased qname; the IP is whatever precedes `.<suffix>`. Matching iterates a map, so overlapping suffixes (`.geo` vs `.mygeo`) resolve randomly — avoid them.
- Replies (TTL 60, authoritative): ACL miss → `REFUSED`; non-TXT → `NOTIMP`; unknown zone or bad IP → `NXDOMAIN`; lookup error → TXT `"ERROR"`; no data or all fields empty → TXT `"UNKNOWN"`.
- `SIGHUP` reloads config and all databases; it is applied only after every zone loads, so a failed reload keeps serving the previous config. `SIGINT`/`SIGTERM` → graceful shutdown.
- Fields are reflection paths over the geoip2 v2 structs with case-sensitive Go field names (`Country.ISOCode`, `City.Names.English`, `Subdivisions[0].Names.English`, `Location.Latitude`). `Names` is a struct: `Names.en`-style keys resolve to empty. Empty values are skipped; an out-of-range index yields empty. City/ASN use `HasData()` to detect "no data", Country does not.
- `mu sync.RWMutex` guards the package-level `cfg`, `zones`, `allowedNets`; hold `RLock` only around the map/database access and release it before writing the reply (as `handleDNS` does). No new global state; tests set `allowedNets` directly.

## Gotchas
- **The Go version lives in three places.** `go.mod`'s `go` directive is the source of truth (CI uses `go-version-file`). The Dockerfile's `golang:` image must be at or above it — official images set `GOTOOLCHAIN=local` and will not download a newer toolchain — and README "Requirements" should match. Dependabot bumps the image only within the same minor, so raising the `go` directive needs a manual Dockerfile and README update.
- The Dockerfile `COPY`s only `go.mod`, `go.sum` and `main.go`: a new `.go` file must be added there **and** to the `paths:` filter in `container.yml` (which triggers on `v*` tags and manual runs).
- `release.yml` runs a real release on tags and `goreleaser release --snapshot` when dispatched from a branch. `.goreleaser.yaml` injects `main.version`/`main.commit`/`main.build` via `-ldflags -X`, which `main.go` does not declare; its `before` hook writes an untracked `COMMIT` file.
- Go modules, GitHub Actions and Docker base images are bumped weekly by Dependabot — don't hand-bump unless asked. Never commit `.mmdb` files or the `./geons` build output.

## For agents
- Changing runtime behaviour → verify normal TXT replies and the failure cases above. New features → tests in `_test.go`, keep `test.yml` in sync.
- Docs: link to `README.md` instead of duplicating configuration; keep README examples aligned with `data/config.yaml`.
