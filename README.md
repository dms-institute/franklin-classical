# Franklin Classical · Open Hardware Design Repository (WIP)

> **Status: Work in Progress — CAD & Simulation Prototypes**
> `physical_validation: false` unless real measured hardware evidence is attached.

Part of [PhysIDE](https://physide.org) and the
[Dynamical Motif Systems Institute (DMSI)](https://dmsinstitute.org).

New contributors: see [START_HERE.md](START_HERE.md).

## Included designs (27 entries in `designs/`)

All macro-scale hardware prototypes (quadcopters, arms, wrists, linear axes,
quadrupeds, humanoids, and care aids) live in `designs/` for easy forking,
pull-request edits, and community build reports via `.github/ISSUE_TEMPLATE/`.

## Self-host this catalog

Serve `site/` with any static host (GitHub Pages, Forgejo/Gitea Pages, or locally):

```sh
python3 -m http.server -d site 8000
```

Then open `http://localhost:8000/`. Catalog metadata follows `physide.hwr.v0.1`
in [`site/index.json`](site/index.json).

## License

Copyright 2026 Dynamical Motif Systems Institute (DMSI).

- **Software** (scripts, build helpers): [Apache-2.0](LICENSE).
- **Hardware designs, CAD JSONs, and BOMs** (`designs/`): [CERN-OHL-P-2.0](LICENSE-HARDWARE).

See [NOTICE](NOTICE) for details. No firearms, weapons, or military designs.
