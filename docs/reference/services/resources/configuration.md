# Resources configuration

The workspace manager loads `services/resources/resources.yaml` in the k.LAB work directory. It records how this service organizes and hosts knowledge. A workspace groups projects. Each registered project may identify its source URL, local path, storage type, workspace, reference worldview and synchronization interval. Registration also records whether the project is locally managed, served or authoritative.

| Configuration area | What to verify |
| --- | --- |
| Workspace and project registrations | Check the workspace, project name, hosting service and revision when two users see different model versions. |
| Resource and component registrations | Check identity, local backing material and privileges. The selected adapter and service must both be available to interpret a description. |
| Publication review | The `publicationReviewWorkflow` configuration names the review workflow, with `asset-review` as the model's default. Check which workflow and stages the hosting service actually offers the caller. |

Use Modeler's project and publication operations for ordinary edits and reviews. The service maintains these registrations as its workspace changes. An administrator can inspect available service settings through the common settings interface. To verify a publication, resolve the asset under the intended reader's identity and inspect its authoritative service and diagnostics. [Common configuration](../index.md#configuration) · [Work in a project](../../../modeling/projects.md)

[Configuration fields and defaults](https://github.com/integratedmodelling/klab-services/blob/8737d5e1f7b5301bbaee8c6cdf8a1936a607116d/klab.core.services/src/main/java/org/integratedmodelling/klab/services/configuration/ResourcesConfiguration.java)

## Catalog database and recovery

Open **Administration → Database** on the Resources dashboard with service administrator access. The selected database holds resource descriptors and versions, permissions, workflow and review state, and discussions. The existing embedded Nitrite database remains the default. To move to MongoDB, supply the connection URI and database name, save the settings and restart Resources. The service imports the current records into a fresh generation before switching. If preparation fails, the prior database stays active and the pending change is reported.

For backups, set `KLAB_RESOURCES_BACKUP_KEY` in the Resources process environment to a Base64-encoded random 32-byte key. Keep it separately for recovery. Configure the server backup directory, then use **Back up now** or set an automatic interval and retention. To restore, place the encrypted archive in that directory, choose **Restore**, confirm and restart. You can cancel a queued restore before restarting. The archive includes the Resources credential vault and managed workspace files. External provider stores, externally mounted projects, and deployment certificates need their own recovery plan. Store archives and their keys separately.

[Persistence and recovery procedure](https://github.com/integratedmodelling/klab-services/blob/10bf052f7488526127f28a8d9fdb4e659569b48a/docs/RESOURCES_PERSISTENCE.md) · [Database HTTP operations](web-api.md#database-administration)
