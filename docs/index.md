# k.LAB Handbook

Two teams studying the same watershed may each publish a map labelled *rainfall*. One map reports an average rate. The other records the amount accumulated during a storm. Both maps can be sound, yet using one in place of the other changes a water balance. To reuse either contribution, a scientist needs to know what it measures, over which area and time, and how the values were obtained.

**k.LAB starts with the scientific question.** A community maintains a shared vocabulary, called a *worldview*, for expressing quantities, subjects and their relationships. A contributor uses that vocabulary to say what a dataset or model can supply and under which conditions. These declarations guide computation. For a request about a particular watershed, k.LAB can find compatible sources, resolve their dependencies and record which method produced the answer.

This is the rationale for a **semantic commons**. A hydrologist can contribute a water-balance model and a survey team can contribute measurements without either team having to redesign the other's workflow. Each can retain custody, licensing terms and attribution. Alternative methods can coexist. A reader can inspect which one was used and judge whether its assumptions fit the study. The **digital twin** is where the reader does that work. It holds the subjects being studied, observations about them, and the evidence and activities behind the results.

## Make an observation

1. **Open Modeler.** Sign in with your certificate and check the four services. In **Workspaces**, find a subject and a quality your project can supply, such as a study region and elevation. [Set up Modeler](guide/setup.md)
2. **Choose the twin.** In **Digital Twins**, open or create a working twin. Check its name in the status bar. Submit the subject definition to the twin and select the resulting individual subject **as context**. [Choose a digital twin](digital-twins/index.md)
3. **Observe and inspect.** Use the observable composer in the twin panel to request the quality. Follow **Activities**, then open the result under **Observations** and check its unit, extent and provenance. [Make your first observation](guide/observations.md)

## Understand a result

A result carries a meaning, a context and a history. Use the Worldview explorer to understand the meaning, then use the twin to inspect the geometry, values, contributing activities and dataflow. [How k.LAB chooses a method](guide/resolution.md) · [Read a result and its provenance](guide/results.md) · [k.LAB terms in context](guide/glossary.md)

Use the **Digital twins** chapter when you return to a study or share it with a colleague. [Compare configurations](digital-twins/topologies.md) to decide who should see the next change. The **Reference** explains what a declaration means, which scope a call requires, and which service owns the answer. [Work in a twin](digital-twins/working.md) · [Languages](reference/languages/index.md) · [Scopes](reference/scopes.md) · [Services](reference/services/index.md)

## Contribute data or knowledge

A resource describes what an adapter can read. A semantic model tells k.LAB what that resource or a computation can measure. You can publish and review these contributions independently. [Import a resource](modeling/resources.md) · [Write a semantic model](modeling/models.md) · [Review a contribution](modeling/review.md)

## Develop with Java

Build a client against the public Java contracts, submit a quality for a subject in an existing twin, or extend a service with a component. The client example includes its Maven project and source. [Set up a Java client](developers/java.md) · [Package a component](developers/components.md)

## Develop with Python

Connect to the four services, submit a quality for a subject, or explore a verified GeoTIFF in a notebook. The notebook starts with downloadable data and can also make a live observation. [Connect a Python application](developers/python/index.md) · [Run the handbook examples](notebooks/index.md)

The founding rationale, governance and architecture are described in the technical note on the commons. [Executable semantics for a knowledge commons](https://github.com/integratedmodelling/klab-services/blob/8737d5e1f7b5301bbaee8c6cdf8a1936a607116d/docs/KLAB.md)
