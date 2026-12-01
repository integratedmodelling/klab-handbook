# Work in a twin

Suppose your twin contains two watersheds and you want to measure elevation in only one. Before submitting, identify the destination twin, the subject to measure and the observer whose perspective the request uses. These selections answer different questions.

| Selection | Where to check it | What it controls |
| --- | --- | --- |
| Focal twin | Twin tab and bottom status bar | Which study receives the activity and the result. |
| Context subject | The twin's observation tree, using **as context** on the individual watershed | Which object bears the quality and supplies its geometry. Selecting a different subject changes the next request. |
| Observer | **Observers** in the twin panel | The observing agent and its perspective. Its *perceived* extent may supply the search area for subjects. Its *occupied* geometry describes where the agent itself is located. |

Selecting another observer preserves the selected context. If a substantial or collective request has no explicit extent, inspect the observer's perceived geometry. For a dependent quality, select a suitable subject. The drop preview is a final opportunity to check the destination, focus and geometry. [First observation walkthrough](../guide/observations.md)

## Follow the work

Use **Activities** to distinguish a running request, a failure and completion. Use **Observations** to open the result and inspect its semantic declaration, geometry, time and relationships. A collective may have no members in the requested area. Its activity outcome helps distinguish that scientific result from an unavailable input.

In the twin graph, focus on an observation, follow a relationship to a related object, and use the graph's history or home control to return. For a spatial quality, choose a marked timeline state and inspect the map and point value where available. To explain a surprising result, compare the selected **Dataflow** with the activities and inputs recorded in **Provenance**. [Read a result and its provenance](../guide/results.md)

## Return to a result

Record the host Runtime, twin ID and observation ID with the declaration, units, geometry and time state. A colleague with access can reopen the same observation. This makes a question about a particular cell or method more precise than a screenshot of a colored layer. [Access and lifetime](lifetime.md)
