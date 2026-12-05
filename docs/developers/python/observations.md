# Submit an observation and follow the result

Choose a twin you can access, an individual subject with geometry in that twin, and a quality supported by its worldview and models. The Runtime's twin inspector supplies the twin ID and subject ID. In the following example, set `KLAB_TWIN_ID`, `KLAB_SUBJECT_ID` and `KLAB_OBSERVABLE` in your environment. Use the profile and credentials from [Connect a Python application](index.md).

```python
import os
from klab_client import Engine, ModelerImpl
from klab_client.errors import WaitTimeout

with Engine(profile, credentials=credentials) as engine:
    engine.wait_ready(timeout=60)
    client = engine.client
    twin = client.attach_context(os.environ["KLAB_TWIN_ID"])
    focus = twin.within(int(os.environ["KLAB_SUBJECT_ID"]))
    observable = client.reasoner.resolve_observable(os.environ["KLAB_OBSERVABLE"])
    modeler = ModelerImpl()
    modeler.open_context(focus)
    job = modeler.observe(observable)
    try:
        observation = job.result(timeout=120)
    except WaitTimeout:
        print("Still pending. Retain the job ID and twin/subject IDs:", job.id)
    else:
        print(observation.id, observation.get_urn(), observation.units)
        graph = focus.digital_twin.knowledge_graph
        page = graph.neighbors(observation, direction="incoming")
        for link in page.links:
            print(link.relationship, link.source.urn)
```

A wait timeout leaves the submitted work at the Runtime. Reopen the same authorized scope and call `focus.job(job_id).result(timeout=120)` while that job remains available. Check the observation's notifications and scientific coverage before using its values. Graph reads are paged. An empty page can reflect the relationship direction or the available evidence.

To create your own study, create a session, call `session.create_context()` and submit an individual with an explicit grid. Scope the quality with `context.within(subject)`. The notebook includes a complete example and releases the temporary context and session after the read. Keep shared or persistent twins in their owner's control. [Run the staging observation](../../notebooks/index.md) · [Equivalent Java workflow](../observations.md)
