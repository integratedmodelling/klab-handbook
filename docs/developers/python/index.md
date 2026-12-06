# Connect a Python application

Use the Python client to ask the same scientific question as Modeler, then bring the committed values into your application. To explore an existing result without connecting to any services, start with the [handbook notebook](../../notebooks/index.md).

## Install the client

Install Git and Python 3.11 or newer. In your project's Python environment, the following command installs the latest integrated client from `develop`. The `local` extra enables certificate authentication and the `analysis` extra enables georeferenced raster analysis. For a first installation, the notebook guide shows how to create a private environment on Windows, macOS or Linux. [Step-by-step setup](../../notebooks/index.md#install-and-start-jupyterlab)

```sh
python -m pip install --upgrade "klab-python-client[analysis,local] @ git+https://github.com/integratedmodelling/klab-services.git@develop#subdirectory=python-client"
```

A fresh installation follows the branch at install time. To refresh an existing installation when the client still reports the same package version, uninstall just the client with `python -m pip uninstall klab-python-client`, then rerun the install command. To reproduce a historical run, replace `@develop` with that run's full commit hash. [pip's Git installation guide](https://pip.pypa.io/en/stable/topics/vcs-support/)

## Open a session with the four services

For a personal four-service installation on the standard local ports, use the ENGINE certificate issued to you by your hub. Set the hub URL to the issuing hub named in the certificate. For a hosted federation, ask its operator for the trusted provider URLs and authentication settings. Pass those URLs to `DeploymentProfile.from_urls` and omit `local_services_dir` for remote-only use. Treat the certificate and issued token as credentials.

```python
from pathlib import Path
from klab_client import DeploymentProfile, Engine, HubCertificateProvider
from klab_client.credentials import LOCAL_SERVICE_URLS

home = Path.home() / ".klab"
profile = DeploymentProfile.from_urls(
    "local services", LOCAL_SERVICE_URLS,
    hub_url="https://integratedmodelling.org/hub",
)
credentials = HubCertificateProvider(home / "klab.cert", local_services_dir=home / "services")
with Engine(profile, credentials=credentials) as engine:
    engine.wait_ready(timeout=60)
    for role, provider in engine.selected.items():
        print(role, provider.service_id)
```

Use `engine.client` inside the open engine. The client carries your authenticated identity and the selected Runtime. The scope of each operation determines what it can read and where it writes. A session groups work. A context scope identifies a digital twin. A focused context selects a subject or observer inside that twin. [Scope reference](../../reference/scopes.md)

| Application task | Public Python API |
|---|---|
| Authenticate, discover providers and check readiness | `Engine`, `DeploymentProfile`, `engine.wait_ready()` |
| Manage the current working context | `ModelerImpl.open_context(context)`, `modeler.observe(observable)` |
| Read project and resource metadata | `client.resources.retrieve(urn, "PROJECT", manifest_only=True)` |
| Interpret scientific terms | `client.reasoner.resolve_concept(text)` and `.resolve_observable(text)` return a Concept and Observable |
| Inspect the Resolver's proposed computation | `context.resolve(observable).result(timeout=60)` |
| Submit work and monitor it on the Runtime | `context.observe(request)` returns a job. Resume with `context.job(job.id)` |
| Create or reopen a twin | `client.create_session()`, `session.create_context()`, `client.attach_context(root_id)` |
| Inspect observations and relationships | `context.observations(limit=16)`, `context.digital_twin.knowledge_graph.neighbors(observation)` |
| Read scientific data | `observation.fetch_data(...)`, `observation.export_to_file(...)`, `export_raster_stack(...)` |

Continue with [an observation in a twin](observations.md) and [scientific data](data.md). Current qualification covers initial connection, scoped observations and selected data paths. The parity plan records outstanding work on temporal storage, monitoring after disconnects, authoring and optional service protocols. [Versioned SDK and Java parity matrix](https://github.com/integratedmodelling/klab-services/blob/56c065330f2d68a1b7b866b64fd6854d65e4e189/python-client/docs/java-parity.md)
