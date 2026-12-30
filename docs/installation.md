# Installation and runtime prerequisites

## Supported offline environment

The README records OSMnx 2.1.1 in a historical Python 3.12 fleet environment. The offline examples require the repository's pinned `requirements.txt` and do not require Overpass/geocoding access.

Linux/macOS:
```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m unittest discover -s tests -v
python examples/04-full-workflow/run.py
```

Windows PowerShell:
```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m unittest discover -s tests -v
python examples/04-full-workflow/run.py
```

Expected offline result is a four-node/five-edge synthetic directed graph, route `[0, 1, 3]` with length 200 m, and GraphML/GeoJSON outputs. Use a disposable working directory and review output paths before cleanup.

## Optional Overpass access

Live place queries require outbound access to Overpass and a separately approved place/query scope. Keep `OX_DEMO_PLACE` unset for deterministic offline tests. Do not invent or publish a real-place demo scope. Respect Overpass usage policy and rate limits; no live request is part of install verification.

**Status: README documents pinned offline dependencies and CI artifact tests; live Overpass and historical fleet Windows environment remain unverified.**
