# Resources web API

The following operations require an authenticated user and are relative to the Resources service root. Use the uppercase knowledge-class name, and percent-encode an asset's URN as a single path value.

| Method and route | Request and response |
| --- | --- |
| `GET /api/v1/list/{knowledgeClass}` | Returns the visible assets of that class. For `WORLDVIEW`, `worldviewHeaders=true` requests lightweight headers. |
| `GET /api/v1/resolve/{knowledgeClass}/{urn}` | Returns a `ResourceSet` with locations, dependencies and notifications. |
| `GET /api/v1/retrieve/{knowledgeClass}/{urn}` | Returns the requested concrete asset. For a project, `manifestOnly=true` selects its manifest. |
| `PUT /api/v1/submit/{knowledgeClass}/{submissionMode}/{urn}` | Accepts a serialized asset and returns workspace change sets. The path, mode and payload must agree and the caller needs mutation rights. |

For a read-only check, set `RESOURCES_ROOT` to the advertised service root and supply a user token. Compare the returned projects with the workspaces visible to that same user in Modeler.

```sh
curl --fail --header "Authorization: Bearer $KLAB_TOKEN" "$RESOURCES_ROOT/api/v1/list/PROJECT"
```

Resolve an asset when you need its dependency closure. Retrieve it when you need the full definition. An empty result with diagnostics deserves inspection before a client tries an alternative source. [Common service contracts](../index.md) · [Resources public API](api.md)

[HTTP controller and request types](https://github.com/integratedmodelling/klab-services/blob/8737d5e1f7b5301bbaee8c6cdf8a1936a607116d/klab.services.resources.server/src/main/java/org/integratedmodelling/resources/server/controllers/ResourceCRUDController.java)

## Database administration

These routes require service administrator access. Configuration and restore requests can schedule work for the next Resources restart. [Catalog database and recovery](configuration.md#catalog-database-and-recovery)

| Method and route | Operation |
| --- | --- |
| `GET /api/v1/admin/database` | Read the database and backup status. |
| `PUT /api/v1/admin/database` | Save database and backup settings. |
| `POST /api/v1/admin/database/backup` | Create a manual encrypted backup. |
| `POST /api/v1/admin/database/restore` | Queue a restore using the archive name in the `backup` field. |
| `DELETE /api/v1/admin/database/restore` | Cancel a queued restore. |

[Database controller](https://github.com/integratedmodelling/klab-services/blob/10bf052f7488526127f28a8d9fdb4e659569b48a/klab.services.resources.server/src/main/java/org/integratedmodelling/resources/server/controllers/ResourcesDatabaseController.java)
