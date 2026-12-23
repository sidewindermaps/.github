# Sidewinder Maps

We build [Sidewinder](https://github.com/sidewindermaps/sidewinder), an open-source routing engine in Rust for biking, walking, public transit, and driving on OpenStreetMap, Copernicus elevation, and GTFS. It started as a replacement router for [Streeter](https://streeter.city), our city cycling and walking app, and runs in production worldwide at [sidewinder.city](https://sidewinder.city).

## What it does

Sidewinder compiles any `.osm.pbf` extract into a Hilbert-ordered, memory-mapped graph (`.swmap`) and serves a `/v1` HTTP API from a single static Rust binary with no external runtime dependencies.

Built-in profiles compile into Turn-Table Customizable Contraction Hierarchies (`.tt`) so exact turn-aware queries search the junction hierarchy directly. Per-request preferences (`0.2` to `5.0` across bike, walk, and car weights) run on exact CCH potentials without rebuilding the graph, with optional background acceleration for recurring custom profiles.

On a 6-CPU Linux `arm64` Missouri extract (2.07M junctions, no elevation, warm HTTP p50), Sidewinder is faster than OSRM CH, GraphHopper CH/LM, and Valhalla across most single-route, custom-profile, and small-matrix workloads while using a fraction of the build time and memory:

| Workload | Sidewinder (slim) | OSRM CH | GraphHopper CH / LM | Valhalla |
|---|---:|---:|---:|---:|
| Car (`5` / `60` / `467 km`) | **0.39 / 0.65 / 1.55 ms** | 0.44 / 1.01 / 2.24 ms | 1.19 / 2.23 / 3.39 ms (CH) | 5.88 / 10.4 / 17.1 ms |
| Bike `direct` (`8` / `124` / `508 km`) | 0.71 / **1.46** / **3.29 ms** | **0.62** / 2.29 / 5.75 ms | 1.43 / 2.88 / 6.19 ms (CH) | 10.8 / 113 / 424 ms |
| Custom bike (`8` / `124` / `508 km`) | **1.84 / 66.0 / 146 ms** | — | 7.86 / 96.8 / 403 ms (LM) | 11.0 / 103 ms / — |
| Build time (6 CPUs) & warm RSS | **21.7 s, 721 MiB** (37.9 s, 905 MiB w/ 2 `.tt`) | 283 s, 1.20 GiB (1 prof) | 97–338 s, 2.7–3.0 GiB | 61.5 s, 4.66 GiB |

For cycling and walking, the engine parses bike infrastructure per travel direction (contraflow lanes, one-side tracks, painted vs. protected lanes, buffers, and surface quality) and prices busy roads and unsignalized crossings during search, returning signal status, road class, lane count, and speed limit on each busy crossing. On moderate and busy streets, the walking search tracks which side of the road a pedestrian is on even when OpenStreetMap maps the road as a single centerline. Public transit uses built-in RAPTOR over compiled GTFS feeds, paired with the caller's actual bike or walk profile at both ends.

## Open source

The graph builder, CLI router, GTFS transit planner, and `/v1` HTTP server live in one Rust workspace at [sidewindermaps/sidewinder](https://github.com/sidewindermaps/sidewinder).

- [Quick start](https://github.com/sidewindermaps/sidewinder#quick-start)
- [Benchmarks and methodology](https://github.com/sidewindermaps/sidewinder/blob/main/docs/BENCHMARKS.md)
- [Architecture](https://github.com/sidewindermaps/sidewinder/blob/main/docs/ARCHITECTURE.md)
- [HTTP API reference](https://github.com/sidewindermaps/sidewinder/blob/main/docs/API.md)

## Hosted service

[sidewinder.city](https://sidewinder.city) runs the open-source engine worldwide alongside separate hosted services for place search, geocoding, and cycling and walking vector tiles.

## License and security

Sidewinder is licensed under [AGPL-3.0-only](https://github.com/sidewindermaps/sidewinder/blob/main/LICENSE). For [commercial licensing](https://github.com/sidewindermaps/sidewinder/blob/main/LICENSE-COMMERCIAL.md), email [hello@sidewinder.city](mailto:hello@sidewinder.city). Report security issues privately through [GitHub Security Advisories](https://github.com/sidewindermaps/sidewinder/security/advisories/new).
