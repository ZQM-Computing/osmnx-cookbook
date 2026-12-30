# OSMnx Cookbook — build street graphs, route, and export map-ready artifacts

<!-- ZQM-START -->
<!-- markdownlint-disable MD033 -->
<p align="center">
  <strong>ZQM Computing — Geospatial Engineering & Scientific Computing</strong><br>
  <a href="https://github.com/ZQM-Computing">ZQM Computing</a>
</p>
<!-- markdownlint-enable MD033 -->
<!-- ZQM-END -->

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)


## Purpose and scope

A **OSMnx cookbook** for street networks, routing, and OpenStreetMap graphs in Python. Patterns are drawn from the ZQM fleet's OSMnx work, including its street-network graph builds and the transient Overpass 502 overloads that a delayed retry clears. It is intended for Geospatial developers who analyze streets, routes, and places from OpenStreetMap. Validate each pattern against your own data, software versions, and operating environment before adopting it.

Geospatial developers who analyze streets, routes, and places from OpenStreetMap.

## Status

**Status:** Active, public. Four example directories exist. Offline tests cover synthetic graph routing, prove retries apply only to transient HTTP statuses (429/502/503/504) and network timeouts/connections, and validate the full workflow's GraphML/GeoJSON artifacts; live fleet and external-service validation remains pending.

**What this repository is:** OSMnx patterns — see the table below.

**What it contributes:** Part of the ZQM Computing geospatial portfolio. The umbrella index for the series is [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks).

**Standing:** This repository is maintained independently. Automated checks cover only the paths and environments configured in its workflows; they do not establish production readiness or operational certification.

## Installation

See [docs/installation.md](docs/installation.md) for software setup, platform prerequisites, and verification boundaries.

## Prerequisites

Fleet paths and versions below are a historical snapshot from the Oct 2026 creation wave; verify against the current fleet before use.

- OSMnx 2.1.1 in the fleet wave9 Python environment (`C:\geo-tools\wave9-venv` on Node-1 and Node-3; invoke its `Scripts\python.exe` by full path — bare `python` on Node-1 is the hermes-agent venv and must not be used)
- Network access to the Overpass API for live passes (the offline synthetic-graph sections run without it)

## Quickstart

The offline workflow is runnable with the repository's pinned requirements and does not require geocoding or Overpass access. From the repository root:

```bash
python -m pip install -r requirements.txt
python -m unittest discover -s tests -v
python examples/04-full-workflow/run.py
```

Expected result: a four-node/five-edge synthetic directed graph, route `[0, 1, 3]` with length 200 m, and `output/graph.graphml` plus `output/route.geojson`. The live place query is skipped unless `OX_DEMO_PLACE` is set; the approved demo place remains intentionally unresolved. Run from a disposable working directory or remove only the generated `output/` artifacts after review. CI validates offline artifacts and retry contracts, not live Overpass behavior or the fleet Windows environment.

## Examples / Patterns

### Patterns

| # | Example | What it demonstrates | Status |
|---|---------|----------------------|--------|
| 01 | [examples/01-graph-from-place](examples/01-graph-from-place) | Building a street-network graph for a place | Code + offline tests; live query pending |
| 02 | [examples/02-routing](examples/02-routing) | Shortest paths and route attributes on the graph | Synthetic graph assertions |
| 03 | [examples/03-overpass-notes](examples/03-overpass-notes) | Handling transient Overpass overloads with delayed retries | Offline retry contracts; live API pending |
| 04 | [examples/04-full-workflow](examples/04-full-workflow) | End-to-end: place → graph → routes → artifacts | Offline GraphML/GeoJSON artifacts tested |

### Repository layout

```text
osmnx-cookbook/
├── examples/
│   ├── 01-graph-from-place/
│   ├── 02-routing/
│   ├── 03-overpass-notes/
│   └── 04-full-workflow/
├── README.md
└── LICENSE
```

## Validation

### Validation

The `examples.yml` workflow installs `requirements.txt`, compiles examples/tests, and runs unittest offline; it explicitly makes no geocoding or Overpass requests. Tests verify synthetic graph routing, retry classification for transient HTTP/network failures, and GraphML/GeoJSON artifacts. They do not validate live place queries, Overpass rate limits/delays, OSMnx behavior on the fleet Windows virtual environment, or any real-place demo scope. Keep `OX_DEMO_PLACE` unset for the deterministic offline path unless the demo scope is separately approved.

## Coordinate reference systems and spatial semantics

### Coordinate reference systems and spatial semantics

The offline GraphML graph uses synthetic nodes and edge lengths expressed in metres; the workflow's GeoJSON route coordinates are ordered longitude/latitude under GeoJSON's WGS 84 semantics. These synthetic coordinates are not a real-place fixture. Live OSMnx graphs use OpenStreetMap geometry and require explicit verification of graph CRS, projection, and edge-length semantics before measurement or export. Project to an appropriate local CRS for planar distance/area analysis; do not interpret angular degrees as metres. Preserve source tags and the transformation/projection used for derived metrics.

## Data provenance and licensing

### Data provenance and licensing

The offline graph, route, and three station-independent routing cases are synthetic test fixtures. Live graph retrieval, when explicitly enabled, queries OpenStreetMap through Overpass; record query scope, retrieval time, OSM attribution, and applicable ODbL obligations for derived/distributed data. The sanctioned real-place demo scope remains unresolved; do not invent a place name or publish a real-place fixture. Repository code is MIT-licensed; OSM data, OSMnx, NetworkX, and upstream services retain their own licenses and terms.

## Performance and operational limits

### Performance and operational limits

CI covers a four-node/five-edge synthetic graph and offline artifact generation. It does not benchmark large network downloads, graph memory, route-query throughput, Overpass capacity, or Windows runtime behavior. Retry delays of 30 and 120 seconds are documented starting values, not fleet-measured timings. Keep queries small, honor upstream service limits, and never use retries to justify bulk downloading or bypass rate limits. Benchmark representative graph sizes and workload before capacity claims.

## Security

### Security

Use only domains/areas you are authorized to query and respect OpenStreetMap/Overpass usage policies. Keep API/proxy credentials, if any, out of source and logs. Treat downloaded OSM tags and place strings as untrusted input; validate file paths and outputs. Review exported GraphML/GeoJSON for precise locations or sensitive infrastructure before publication. The offline tests do not establish live-service security or privacy compliance.

## Relationships

### Relationships

- **Vector analysis:** [GeoPandas cookbook](https://github.com/ZQM-Computing/geopandas-cookbook) documents downstream GeoDataFrame operations; no automatic data flow is provided.
- **Routing database alternative:** [pgRouting cookbook](https://github.com/ZQM-Computing/pgrouting-cookbook) covers database-backed network routing; it is a separate implementation.
- **Map display:** [MapLibre cookbook](https://github.com/ZQM-Computing/maplibre-cookbook) documents browser rendering; the GeoJSON output can be consumed separately.
- **Documentation relationship:** [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks) indexes the series.

### More from this series

- [geopandas-cookbook](https://github.com/ZQM-Computing/geopandas-cookbook) — GeoDataFrame patterns: joins, overlays, and spatial analysis
- [pgrouting-cookbook](https://github.com/ZQM-Computing/pgrouting-cookbook) — Shortest path, driving distance, isochrones, turn restrictions
- [maplibre-cookbook](https://github.com/ZQM-Computing/maplibre-cookbook) — Custom layers, 3D terrain, performance tuning, interactive maps

## Maintenance

### Maintenance

Maintained independently by ZQM Computing. The documented fleet target is OSMnx 2.1.1 in the wave9 Python environment on Node-1/Node-3; recheck the absolute Windows interpreter path and package versions before use. The CI workflow runs Python 3.11 on the self-hosted Linux runner. The real-place demo scope and live Overpass behavior remain open validation items.

### Roadmap

- Code pass: four example directories with offline synthetic-graph and retry tests.
- Validate the transient retry behavior against a controlled Overpass HTTP failure and the live fleet OSMnx 2.1.1 runtime.
- Run the offline workflow on Windows in the fleet virtual environment and compare GraphML/GeoJSON artifacts against the Ubuntu CI output.
- Confirm the live place-query scope, artifact paths, and retry delays against the target environment.

## Contributing

A contributing guide lands with the first pattern pass. Report security issues to <zqmcomputing@gmail.com> — please do not open a public issue for those.

## License

### License

MIT — see [LICENSE](LICENSE). OpenStreetMap data, OSMnx, NetworkX, and upstream services retain their own terms.
