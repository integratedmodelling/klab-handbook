# Resources configuration

The workspace manager loads `services/resources/resources.yaml` in the k.LAB work directory. It records how this service organizes and hosts knowledge. A workspace groups projects. Each registered project may identify its source URL, local path, storage type, workspace, reference worldview and synchronization interval. Registration also records whether the project is locally managed, served or authoritative.

| Configuration area | What to verify |
| --- | --- |
| Workspace and project registrations | Check the workspace, project name, hosting service and revision when two users see different model versions. |
| Resource and component registrations | Check identity, local backing material and privileges. The selected adapter and service must both be available to interpret a description. |
| Publication review | The `publicationReviewWorkflow` configuration names the review workflow, with `asset-review` as the model's default. Check which workflow and stages the hosting service actually offers the caller. |

Use Modeler's project and publication operations for ordinary edits and reviews. The service maintains these registrations as its workspace changes. An administrator can inspect available service settings through the common settings interface. To verify a publication, resolve the asset under the intended reader's identity and inspect its authoritative service and diagnostics. [Common configuration](../index.md#configuration) · [Work in a project](../../../modeling/projects.md)

[Configuration fields and defaults](https://github.com/integratedmodelling/klab-services/blob/8737d5e1f7b5301bbaee8c6cdf8a1936a607116d/klab.core.services/src/main/java/org/integratedmodelling/klab/services/configuration/ResourcesConfiguration.java)
