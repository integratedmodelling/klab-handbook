# Access and lifetime

When a study must survive a break in fieldwork or be available to a collaborator, choose its host, access rights and persistence at creation. They answer different questions. The host stores the study, its rights determine who may work with it, and its persistence policy determines when the host can remove or reset it.

## Arrange access

The Modeler creation form displays the initial rights. In this edition its access-settings chooser does not change those rights. If collaborators need different access, agree on the arrangement with the hosting Runtime administrator before creating the twin. In the Runtime web dashboard, a publicly visible twin can expose a readable map or graph. Submitting observations and deleting a twin require the corresponding permissions. Sharing a URL or an identifier leaves the configured rights in effect.

Give your collaborator the Runtime identity, twin ID and, for a specific finding, the observation ID and time state. Ask them to open the twin using their own identity. A recipient who can read a result may still need separate access to its source resources or models to repeat the computation.

## Share a launch, a report or a result

A [template link](topologies.md#a-fresh-study-at-each-launch) starts a separate instance. In a hierarchy, every child keeps access to its original live parent, even after the owner withdraws the launch link. A [guest report](topologies.md#publish-a-report-for-guests) discloses only the published content to anyone with its link. A [federation link](topologies.md#choose-what-crosses-a-link) can restrict selected observations and operations to a Hub account or group.

## Choose a persistence policy

| Policy | What happens to the study |
| --- | --- |
| `EXPLICIT_ACTION` | Keeps the twin until an authorized user explicitly deletes it. Suitable for a study you intend to revisit. |
| `IDLE_TIMEOUT` | The Runtime can delete the twin after its configured period of inactivity. |
| `REINITIALIZED_ON_TIMEOUT` | Inactivity can reset the twin to an empty state. A reusable demonstration can start again with the same twin identity. |
| `SERVICE_SHUTDOWN` | A host shutdown can end the study. |
| `ONE_OFF` | The twin is intended to end with its containing scope, for example in a test. |

Closing a Modeler tab changes your view. Explicit twin deletion removes its observations, storage and schedule. A surviving twin can reopen committed observations after a host restart. Check any activity that was running at shutdown before treating its simulation as complete. The Runtime's idle settings govern the two timeout policies. [Runtime configuration](../reference/services/runtime/configuration.md)

For a reproducible handoff, record the result and the evidence needed to interpret it while the twin is accessible. Check that any export you rely on actually produced a readable file. [Read and cite a result](../guide/results.md) · [Java scope lifetime](../developers/observations.md#manage-scope-lifetime)
