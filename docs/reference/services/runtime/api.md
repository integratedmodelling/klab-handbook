# Runtime public API

Use `org.integratedmodelling.klab.api.services.RuntimeService` for operations hosted on a particular Runtime. Begin in a user scope to discover a twin, then use its context scope for observation work.

| Operation | Scope and inputs | Result |
| --- | --- | --- |
| `getContextInfo(user)` | The caller's user scope | Visible `ContextInfo` entries. Use each saved configuration to identify the host and twin. |
| `getConfiguration(id, user)` | A twin ID on this Runtime and the user | The saved `DigitalTwin.Configuration` when available. Confirm that the returned configuration identifies the expected twin. |
| `user.connect(configuration)` | An authorized user and the retrieved configuration | A `ContextScope` connected to the existing twin. For a new twin, create a context from a session on the chosen Runtime. |
| `submit(observation, scope)` | An observation and its context scope | A future for the resulting observation. The client observation builder offers a convenient entry point for setting geometry and submitting. |
| `getCommit(commitId, scope)` | A committed revision in this twin and an authorized context | The knowledge-graph commit for inspecting recorded work. |

In a client, select the particular subject using `twin.within(subject)`. Resolve the full observable in that view, set the geometry and submit. Inspect the returned observation, including its notifications and whether it is empty, before consuming values. A timeout ends the caller's wait. Inspect the activity before resubmitting. [Complete Java example](../../../developers/observations.md) · [Runtime web API](web-api.md)

## Compose and follow sources

Start with the [Java example](../../../digital-twins/topologies.md#connect-from-java). `ContextScope.connectReadOnlyOn` creates an inspection view. `connectOn` with another root and a request UUID requests scientific composition. If the owner supplies only published routes, `TwinComposition.connect` opens the new view from those routes.

Use `RuntimeService.compositionOutcome` to check a request and `refreshComposition` to advance an on-demand view. `twinLinks` and `setTwinLinks` let the owner read and replace a versioned link policy. For unattended work, obtain a Hub grant and the source owners’ approvals before calling `bindCompositionDelegation` or `bindCompositionDependencies`. Use `watchComposition` to send events to a deployed twin owned by the caller on the same host.

[Full RuntimeService interface](https://github.com/integratedmodelling/klab-services/blob/8e2be32c0f520ee4653940a967997ea7889a42ad/klab.core.api/src/main/java/org/integratedmodelling/klab/api/services/RuntimeService.java)
