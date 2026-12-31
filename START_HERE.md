# Start here: Franklin Classical

This repo holds work-in-progress open hardware designs (drones, arms, wheeled and legged robots, care aids) and a small website that lists them. Nothing here has been physically validated.

## Read in

1. [README.md](README.md): status, layout and licenses.
2. `designs/`: one folder or JSON file per design.
3. [site/index.json](site/index.json): the catalog the website reads.

## Setup

```sh
python3 -m http.server -d site 8000
```

Open http://localhost:8000.

## Good first tasks

1. Check one design's parts list for parts that are missing, discontinued or don't fit together.
2. Print or build one part and report what matched and what did not.
3. Improve the assembly notes for one design.

Keep `physical_validation` set to `false` unless you attach real measurements. No weapons or military designs.

## How to contribute

1. Create a branch from `main` and keep the change small.
2. Open a pull request against `main` on [DMSI Git](https://git.dmsinstitute.org/DMSI/franklin-classical).

## Who to ask

David (DMSI). Ask in your pull request, or email contact@dmsinstitute.org.
