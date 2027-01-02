# GeoNS - Lightweight DNS Server for IP Geolocation

A small, fast DNS microservice that returns geolocation for IP addresses as TXT records, using [MaxMind GeoLite2](https://dev.maxmind.com/geoip/geoip2/geolite2/) and [GeoIP2](https://dev.maxmind.com/geoip/docs/databases/city-and-country/) databases (Country, City, ASN). It is a database access interface over the DNS protocol: high-load systems can query it without linking GeoIP libraries or handling database updates themselves.

- [Features](#features)
- [Requirements](#requirements)
- [Installation](#installation)
- [Configuration](#configuration)
- [Configuration Options](#configuration-options)
- [Available Fields](#available-fields)
- [Usage](#usage)
- [Architecture](#architecture)
- [Troubleshooting](#troubleshooting)
- [License](#license)
- [Acknowledgments](#acknowledgments)

## Features

- **Multi-database support** — Country, City and ASN databases
- **Multi-zone configuration** — one domain suffix per database
- **Configurable response fields** — any field of the GeoIP2 record via dot-notation paths, including array indexing (`Subdivisions[0]`)
- **Access control** — CIDR allow-list
- **Hot reload** via `SIGHUP`, graceful shutdown via `SIGINT`/`SIGTERM`
- **IPv4 and IPv6**
- **Minimal dependencies**, static binary, `scratch` container image

## Requirements

- Go 1.27 or higher
- One or more MaxMind `.mmdb` files: GeoLite2/GeoIP2 Country and City, GeoLite2 ASN

## Installation

```bash
git clone https://github.com/viktor45/geons.git
cd geons
go mod download
```

Download the `.mmdb` files you need from MaxMind and put them in `data/` next to `config.yaml`.

## Configuration

The server reads `./data/config.yaml` by default; set `GEONS_CONFIG` to point at another file. The file supports multiple zones, each with its own database and response format. A commented example with all three zones is in [`data/config.yaml`](./data/config.yaml):

```yaml
server:
  port: 5300
  bind_address: "127.0.0.1" # "0.0.0.0" to listen on all interfaces
  # Whitelist of networks (CIDR) that are allowed to make requests
  allowed_clients:
    - "127.0.0.0/8"

# Only the zones listed here are loaded; comment out the ones you don't need
zones:
  - name: ".geons" # 8.8.8.8.geons -> "US|United States"
    database:
      path: "GeoLite2-Country.mmdb"
      type: "country"
    response:
      separator: "|"
      fields:
        - "Country.ISOCode"
        - "Country.Names.English"

  - name: ".asn" # 8.8.8.8.asn -> "15169|Google LLC"
    database:
      path: "GeoLite2-ASN.mmdb"
      type: "asn"
    response:
      separator: "|"
      fields:
        - "AutonomousSystemNumber"
        - "AutonomousSystemOrganization"

  - name: ".geocity" # 8.8.8.8.geocity -> "Mountain View|California|US|37.4056|-122.0775|America/Los_Angeles"
    database:
      path: "GeoLite2-City.mmdb"
      type: "city"
    response:
      separator: "|"
      fields:
        - "City.Names.English"
        - "Subdivisions[0].Names.English"
        - "Country.ISOCode"
        - "Location.Latitude"
        - "Location.Longitude"
        - "Location.TimeZone"
```

Relative `database.path` values are resolved against the directory of the config file.

### Containerized environments

Prebuilt images are published to `ghcr.io/viktor45/geons` on every `v*` tag. Mount a `data` directory (config and `.mmdb` files) at `/data`; the image reads `/data/config.yaml`.

```bash
docker pull ghcr.io/viktor45/geons:latest
docker run -d -p 5300:5300/udp -v $(pwd)/data:/data:ro ghcr.io/viktor45/geons:latest
```

Podman:

```bash
podman run --name geons --replace --rm --cgroups=split --sdnotify=conmon -d \
  -v $(pwd)/data:/data:ro,z,shared -p 5300:5300/udp ghcr.io/viktor45/geons:latest
```

See [Dockerfile](Dockerfile), [compose.yaml](compose.yaml) and the systemd quadlet [geons.container](geons.container).

## Configuration Options

### `server`

- `port` — UDP port to listen on (required)
- `bind_address` — IP to bind to (default: `127.0.0.1`)
- `allowed_clients` — CIDR ranges allowed to query; everyone else gets `REFUSED`

### `zones`

- `name` — domain suffix served by this zone (e.g. `.geons`)
- `database.path` — path to the `.mmdb` file
- `database.type` — `country`, `city` or `asn`
- `response.separator` — string between field values in the TXT reply
- `response.fields` — field paths to extract (see [Available Fields](#available-fields))

## Available Fields

`fields` are dot-notation paths into the [geoip2-golang v2](https://github.com/oschwald/geoip2-golang) record structs, using the exact (case-sensitive) Go field names. Localized names are typed fields: `English`, `German`, `Spanish`, `French`, `Japanese`, `Russian`, `SimplifiedChinese`, `BrazilianPortuguese`. Array elements are addressed as `Subdivisions[0]`; an out-of-range index or missing field yields an empty value, which is left out of the reply. If every field is empty the server answers `UNKNOWN`.

### Country (`type: country`) — `geoip2.Country`

- `Country.ISOCode`, `Country.Names.English`, `Country.Names.Russian`, ...
- `Continent.Code`, `Continent.Names.English`
- `RegisteredCountry.ISOCode`, `RepresentedCountry.ISOCode`

### City (`type: city`) — `geoip2.City`

- `City.Names.English`, `City.GeoNameID`
- `Subdivisions[0].ISOCode`, `Subdivisions[0].Names.English`, `Subdivisions[1].Names.English`
- `Country.ISOCode`, `Country.Names.English`
- `Location.Latitude`, `Location.Longitude`, `Location.TimeZone`
- `Postal.Code`, `Continent.Code`, `Continent.Names.English`

### ASN (`type: asn`) — `geoip2.ASN`

- `AutonomousSystemNumber` (e.g. `15169`), `AutonomousSystemOrganization` (e.g. `Google LLC`)

## Usage

### Running the Server

```bash
go run main.go
# or
go build -o geons && ./geons
```

### Querying

Use `dig`, `host`, or any DNS client against `127.0.0.1:5300`. The query name is `<ip><zone>`; client examples in several languages are in [examples/](./examples/README.md).

```bash
dig +short TXT 8.8.8.8.geons @127.0.0.1 -p 5300 # "US|United States"
dig +short TXT 8.8.8.8.geocity @127.0.0.1 -p 5300 # "Mountain View|California|US|37.4056|-122.0775|America/Los_Angeles"
dig +short TXT 8.8.8.8.asn @127.0.0.1 -p 5300 # "15169|Google LLC"
dig +short TXT "2001:4860:4860::8888.geons" @127.0.0.1 -p 5300 # IPv6
```

`host` works too, except on macOS where it cannot take a port:

```bash
host -p 5300 -t txt 8.8.8.8.geons 127.0.0.1
```

Replies are TXT records with TTL 60. Non-TXT queries get `NOTIMP`; a client outside `allowed_clients` gets `REFUSED`; an unknown zone or invalid IP gets `NXDOMAIN`; a database error answers `ERROR`.

### Hot Reload

`kill -HUP <pid>` re-reads the config and re-opens every database. The new config is applied only once all zones have loaded, so a bad config or a missing database file leaves the server running with the previous one. Useful after updating the `.mmdb` files.

### Graceful Shutdown

`Ctrl+C`, `kill -INT <pid>` or `kill -TERM <pid>` stop the server cleanly.

## Architecture

```
query ─▶ ACL check ─▶ zone (by suffix) + IP (by prefix) ─▶ MaxMind lookup ─▶ field extraction ─▶ TXT reply
```

1. The client IP is checked against `allowed_clients`.
2. The lower-cased query name is matched against the zone suffixes; the remainder is parsed as an IP address.
3. The zone's database is looked up (`Country`, `City` or `ASN`).
4. The configured fields are extracted by reflection and joined with the separator.

Each zone is independent (own database and field list). Config, zones and the allow-list are guarded by a `sync.RWMutex`: queries take a read lock only for the lookup, and a reload swaps everything under the write lock.

## Troubleshooting

### Server won't start

- `server.port` is missing, or the port is already in use
- YAML syntax error, or no zone is configured
- `database.type` must be `country`, `city` or `asn`
- A `.mmdb` file is missing — relative paths are resolved from the config file's directory

### Access denied

- The client IP must fall into one of the `allowed_clients` CIDR ranges (e.g. `192.168.1.0/24`)

### Empty or incorrect responses

- The database file must match `database.type` (a Country database with `type: city` returns nothing useful)
- Field names are case-sensitive Go field names: `Country.ISOCode`, not `Country.IsoCode`; localized names are typed fields (`Country.Names.English`), not map keys
- For a zone that is not responding, check that its `name` matches your query suffix (`.geons` for `8.8.8.8.geons`)

## License

MIT — see [LICENSE](LICENSE). All trademarks are the property of their respective owners.

Database Copyright (c) [MaxMind](https://www.maxmind.com/), Inc. — [GeoLite2 EULA](https://www.maxmind.com/en/geolite2/eula), [GeoIP2 EULA](https://www.maxmind.com/en/end-user-license-agreement), [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

## Acknowledgments

- [miekg/dns](https://codeberg.org/miekg/dns) — DNS library for Go
- [oschwald/geoip2-golang](https://github.com/oschwald/geoip2-golang) — MaxMind GeoIP2 reader
- [MaxMind](https://www.maxmind.com/) — GeoIP2/GeoLite2 databases

Contributions are welcome — open an issue or a pull request.
