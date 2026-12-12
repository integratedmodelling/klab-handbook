# k.LAB Handbook

[Read the published handbook](https://integratedmodelling.github.io/klab-handbook/)

The handbook introduces the scientific rationale for a semantic commons and takes readers into Modeler to make an observation. It covers working in digital twins, publishing knowledge and building Java integrations. The reference explains the languages, scopes and four operational services, including their public contracts, configuration and HTTP APIs. [Handbook home](docs/index.md) · [Digital twins](docs/digital-twins/index.md) · [Configurations and topologies](docs/digital-twins/topologies.md) · [Service reference](docs/reference/services/index.md) · [Java guide](docs/developers/java.md)

## Build and read locally

From the repository root, create a virtual environment with `python -m venv .venv`. Activate it with `.venv\Scripts\Activate.ps1` in PowerShell or `. .venv/bin/activate` in a POSIX shell. Then run:

```sh
python -m pip install -r requirements.txt
python -m mkdocs build --strict
python -m mkdocs serve
```

Open the local address printed by MkDocs for search and live preview. The build also writes `site/index.html`, which you can open directly for offline reading. The source pages, figures, styles and complete Maven example live under [docs](docs/). The example has a [build descriptor](docs/examples/observation-client/pom.xml) and [Java source](docs/examples/observation-client/src/main/java/org/example/klab/ObserveQuality.java). Its `--help` path runs without a service connection.

## Maintain the edition

Each push to `main` runs a strict MkDocs build. GitHub Pages publishes the handbook when the build succeeds. [Deployment history](https://github.com/integratedmodelling/klab-handbook/actions/workflows/pages.yml)

Keep the stack checkouts and the `klab-documentation-harvester` skill repository alongside this repository. Invoke the skill on this checkout for subsequent editions. Tell it which readers or tasks to prioritize, and whether a particular change needs an upstream documentation correction. [Get the harvester skill](https://github.com/integratedmodelling/klab-documentation-harvester)

- Edit [harvest.yml](harvest.yml) to change reader priorities, the chapter outline, visual directions or the list of source projects.
- Edit [mkdocs.yml](mkdocs.yml) for the actual navigation, theme and Markdown options. [klab.css](docs/stylesheets/klab.css) controls colors, typography and layout.
- Use the [editorial coverage record](.harvest/coverage.md) to trace a page to its owning evidence. [The accepted inventory](.harvest/inventory.json) pins the contents reviewed for the edition.

To start a new review from the handbook checkout, run:

```sh
python ../klab-documentation-harvester/scripts/harvest.py scan --site . --workspace ..
```

Reconcile changed evidence and reader-facing pages, check the rendered site with a strict build, then run `python ../klab-documentation-harvester/scripts/harvest.py accept --site .`. The current handbook is the baseline for that review. The previous documentation sites have been retired. The Python developers and Notebooks chapters follow the integrated client on `develop`. The verified landing is recorded in `harvest.yml`. Re-execute the downloadable notebook with a fresh install from `develop` when refreshing the examples and record the commit tested in the editorial coverage record.
