# Sidewinder Maps

**Routing for people, not just cars.**

Sidewinder Maps builds open-source routing software in Rust for getting around cities on a bike, on foot, by public transit, and by car — built on OpenStreetMap, Copernicus elevation data, and GTFS.

## Open Source

| Repository | What it is |
|---|---|
| [`sidewindermaps/sidewinder`](https://github.com/sidewindermaps/sidewinder) | Single-binary Rust routing engine (`sidewinder-osm`, `core`, `build`, `transit`, `server`, `cli`). Compiles any `.osm.pbf` extract into a memory-mapped graph and serves a `/v1` HTTP API. |

What the engine handles out of the box:

- **Direction-aware bike infrastructure** — contraflow lanes, one-side tracks, painted vs. protected lanes, buffers, and surface quality.
- **Busy crossings & traffic signals** — priced during search and returned with street class, lane counts, and speed limits.
- **Walking-side modeling** — state-expanded pedestrian routing that stays on one side of busy roads and accounts for unsignaled crossings.
- **Exact turn-aware CH & custom profiles** — Turn-Table CCH for sub-millisecond to low-millisecond queries on built-in profiles, plus CCH potentials and on-demand customization for per-request profiles.
- **Built-in GTFS transit** — RAPTOR transit routing paired with the rider's exact bike or walk profile for access and egress.
- **Single static binary** — hot/cold Hilbert-ordered memory-mapped graphs (`.swmap`), Docker & systemd ready.

See the [API reference](https://github.com/sidewindermaps/sidewinder/blob/main/docs/API.md), [architecture overview](https://github.com/sidewindermaps/sidewinder/blob/main/docs/ARCHITECTURE.md), and [reproducible benchmarks](https://github.com/sidewindermaps/sidewinder/blob/main/docs/BENCHMARKS.md) inside `sidewindermaps/sidewinder`.

## Hosted API

[**sidewinder.city**](https://sidewinder.city) runs the open-source engine worldwide with continuously updated OpenStreetMap extracts, elevation, and GTFS timetables — alongside hosted place search, geocoding, and cycling/walking vector map tiles.

## Licensing & Contact

- **Open source:** GNU Affero General Public License v3.0 (`AGPL-3.0-only`).
- **Commercial licensing:** Available for proprietary embedding or hosted services without AGPL-3.0 obligations — email `hello@sidewinder.city`.
- **Security:** Please report vulnerabilities through GitHub Private Vulnerability Reporting on the relevant repository.
