# Runtime web API

Use the hosting Runtime's service root. Discovering a twin uses the caller's user scope. Submitting or inspecting observations requires the appropriate context and permissions.

| Method and route | Scope, request and response |
| --- | --- |
| `GET /api/v1/contexts` | Returns context information visible to the caller. The configuration supplies the twin ID and name. |
| `GET /api/v1/configuration/{id}` | Retrieves the saved configuration for the named twin under the caller's user scope. |
| `POST /api/v1/connect` | A `ScopeRequest` for the existing twin. Returns its configuration and participates in setting up the client's context. |
| `POST /api/v1/submit` | A context-scoped `ResolutionRequest` with the observation and constraints. The response is a job ID for the observation. |
| `GET /api/v1/observer/{id}/geometry` | Retrieves the visible observer's occupied and perceived geometry in the context. |
| `POST /api/v1/observation/value` | Accepts a `StorageScan.Point` in the context. Returns the supported point value as plain text. |

To list studies available to your identity, set `RUNTIME_ROOT` to the host you intend to use.

```sh
curl --fail --header "Authorization: Bearer $KLAB_TOKEN" "$RUNTIME_ROOT/api/v1/contexts"
```

For a submission, keep the original context for polling and retrieving the job on the **Runtime**. On success, use the observation ID within that twin to inspect its dataflow, provenance and values. The web dashboard also offers readable maps and graphs for twins visible to the visitor. A visible map alone grants no permission to submit observations. [Shared job semantics](../index.md#jobs) · [Work in a twin](../../../digital-twins/working.md)

## Connect and monitor twins

Use the authenticated user scope. The following routes are relative to `/api/v1/twin-compositions`.

| Method and route | Purpose |
| --- | --- |
| `POST` on the base path | Submit a `TwinComposition` to the chosen host. Save the request UUID and the activated context ID. |
| `GET /requests/{id}` | Use the request UUID to inspect the state, projection revision and ordered source positions. |
| `POST /requests/{id}/refresh` | Advance the authorized view from its source journals. |
| `GET /sources/{id}/links` | As the owner, use the source context ID to read the current rules and revision. |
| `POST /sources/{id}/links` | Replace all rules at the expected revision. On HTTP 409, reread and reconcile before retrying. |

On the receiving host, `PUT /api/v1/twin-deployments/{id}/federated-events/{composition}` installs a watch. Use the deployed receiver’s context ID and the composition context ID. `DELETE` on the same route removes it. See [the storm example](../../../digital-twins/topologies.md#one-storm-across-two-regions) and [the full federation API](https://github.com/integratedmodelling/klab-services/blob/8e2be32c0f520ee4653940a967997ea7889a42ad/docs/FEDERATED_TWINS_IMPLEMENTATION.md#http-and-java-entry-points).

[Runtime controller](https://github.com/integratedmodelling/klab-services/blob/8e2be32c0f520ee4653940a967997ea7889a42ad/klab.services.runtime.server/src/main/java/org/integratedmodelling/klab/services/runtime/server/controllers/RuntimeServerController.java) · [Composition controller](https://github.com/integratedmodelling/klab-services/blob/8e2be32c0f520ee4653940a967997ea7889a42ad/klab.services.runtime.server/src/main/java/org/integratedmodelling/klab/services/runtime/server/controllers/RuntimeTwinCompositionController.java) · [Deployment controller](https://github.com/integratedmodelling/klab-services/blob/8e2be32c0f520ee4653940a967997ea7889a42ad/klab.services.runtime.server/src/main/java/org/integratedmodelling/klab/services/runtime/server/controllers/RuntimeTwinDeploymentController.java)
