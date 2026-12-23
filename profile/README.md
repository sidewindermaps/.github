# Sidewinder Maps

We develop [Sidewinder](https://github.com/sidewindermaps/sidewinder), an open-source
routing engine written in Rust. It plans trips by bike, on foot, by public
transit and by car using OpenStreetMap and GTFS.

A bus stop can be just across the street and still take several minutes
to reach on foot. The nearest crossing might be at the end of the block.

On busy streets, Sidewinder tracks which side a pedestrian is on, even
when OpenStreetMap represents the road and both sidewalks with a single
line. The transit planner uses the resulting walking time to decide
which departures are within reach.

For cycling, the engine reads bike lanes and tracks in each direction of
travel. Riders can adjust how much of a detour they're willing to make
for a protected lane or a crossing with a traffic light.

## Running Sidewinder

The graph builder, command-line router and HTTP server ship in one binary.
The [quick start](https://github.com/sidewindermaps/sidewinder#quick-start)
uses a small OpenStreetMap extract from St. Louis. You can use your own
extract and add Copernicus elevation data and local transit schedules.

* [HTTP API](https://github.com/sidewindermaps/sidewinder/blob/main/docs/API.md)
* [Engine architecture](https://github.com/sidewindermaps/sidewinder/blob/main/docs/ARCHITECTURE.md)
* [Benchmarks](https://github.com/sidewindermaps/sidewinder#performance) and [comparisons with other routers](https://github.com/sidewindermaps/sidewinder/blob/main/docs/BENCHMARKS.md)

We also run the engine worldwide at [sidewinder.city](https://sidewinder.city).
Our hosted service includes place search, geocoding and vector tiles for
cycling and walking.

## License and contact

Sidewinder is available under [AGPL-3.0-only](https://github.com/sidewindermaps/sidewinder/blob/main/LICENSE).
For [commercial licensing](https://github.com/sidewindermaps/sidewinder/blob/main/LICENSE-COMMERCIAL.md),
email [hello@sidewinder.city](mailto:hello@sidewinder.city).

Please [report security issues privately](https://github.com/sidewindermaps/sidewinder/security/advisories/new) on GitHub.
