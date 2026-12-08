# Read a result and its provenance

An observation is more than a map layer. Before comparing values or citing a result, establish what was observed, where and when it applies, and how the system produced it.

## Inspect the observation

Open the completed activity in the twin, then open its observation card. Check the meaning, subject, spatial and temporal extent, relationships, and metadata. For a spatially distributed quality, select a timeline state to load its map. When the Runtime supports point inspection, click a location to read its value. Record the unit and selected state alongside the number. Map colors alone cannot supply either.

A collective may complete with zero members in the requested context. That is a different finding from a failed generator, an inaccessible input, or a request that never had an extent. Consult the activity outcome before interpreting a blank display.

## Read an observation table

A named k.IM observation table reduces values from observables in the twin, for example to count grid cells in elevation bands. Use a table definition published in a project you can read. Focus the twin on the study area before submitting the table by its qualified name. In Java, use `engine.observeTable(urn, focus)` and read the completed result through `RuntimeService.readTable(observationId, focus)`. In a Runtime-hosted k.Actors behavior, a focused context proxy can request the table and return a handle with `markdown()` and `csv()` methods.

Start with aligned numeric inputs, explicit bins and simple counts. A bin cut belongs to the higher interval. Keep missing buckets and empty selections distinct from a count of zero. Record the table definition, subject, modeled slice and input revisions with the result. The first implementation covers initialization and unambiguous single-state focus, with explicit initialization selection when several states are present. Check your Runtime's supported subset before using object aggregation, historical selections or continuous refresh.

[Table request examples and supported subset](https://github.com/integratedmodelling/klab-services/blob/10bf052f7488526127f28a8d9fdb4e659569b48a/docs/OBSERVATION_TABLE_IMPLEMENTATION.md#requesting-a-table)

## Follow two kinds of evidence

| Question | View | What to look for |
| --- | --- | --- |
| Which computations were selected? | **Dataflow** | The chosen model or computation and the dependencies it used in this context. |
| Which activities and inputs contributed to the recorded result? | **Provenance** | Links from the result to activities, inputs and other recorded artifacts. |
| How does this result relate to other observations? | Twin knowledge graph and observation relationships | The subject, children and related observations. Refocus on a node to explore its neighborhood. |

The Runtime's web twin view provides **Dataflow** and **Provenance** controls alongside its map. Open the Runtime dashboard from the service card and choose a twin you can read. A bounded graph shows a portion of the recorded work. A result can reuse earlier observations, so the plan for one request need not list every input required to reconstruct a twin from scratch.

![An erosion request for a watershed goes through resolution and contextualization. Committed results retain provenance and can trigger a further request.](../media/observation-cycle.png)

In this illustrated erosion study, rainfall, terrain, soils and cover contribute to the calculation. Monthly steps, 100 m support and the chosen watershed qualify the result. Those are details to recover before comparing it with a second study. The figure comes from the k.LAB services presentation on the semantic commons. [Editable figure](../media/observation-cycle.drawio) · [Source license](../media/klab-services-license.txt)

For a reproducible handoff, record the twin and observation identifiers, observable declaration, subject and observer, geometry and time state, units, and any model, resource version or authority edition the evidence identifies. Include access conditions so a colleague knows which services or projects they need.

## Keep a twin for the intended lifetime

Choose persistence at creation. **Delete only when asked** (`EXPLICIT_ACTION`) is appropriate when you intend to return to a twin until an authorized user deletes it. **Delete after set timeout** permits inactive twins to expire. A demo may use a policy that resets the contents after inactivity. A one-off or service-shutdown policy can discard data when its scope ends or the host shuts down.

Closing a Modeler tab changes your view. Explicit twin deletion removes its observations, storage and schedule. Reopening durable observations after a restart and resuming an interrupted simulation are separate capabilities. Check the state of ongoing work before interpreting a reopened twin. [Twin access and lifetime](../digital-twins/lifetime.md) · [Java scope lifecycle](../developers/observations.md#manage-scope-lifetime)
