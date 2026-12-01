# Diagnose a failed request

Start where the workflow first diverged from what you expected. A problem before submission has different evidence from a Runtime activity that completed without a result.

| Symptom | Check | Next action |
| --- | --- | --- |
| Workspaces are empty or the wrong projects appear | Username, selected Resources service, access to the workspace | Open **User information**, then the Resources dashboard. Switch identity or service as appropriate. |
| The Worldview explorer is empty | The selected Reasoner has loaded your certificate's worldview | Wait for an operational Reasoner and refresh the view. |
| The receiving preview is neutral | Focal twin, context subject, current observer and perceived extent | Select a subject for a quality. For a collective, check the selected observer's perceived geometry. |
| A model works elsewhere but fails here | Activity notifications, model/resource coverage, scale, permissions, required identities and model inputs | Compare with a known working context. Change one condition at a time and retain the original activity ID. |
| The map has no point values | Geometry, observation type, selected time state, Runtime's data support | Inspect the observation card and select a supported spatial quality and time state. |
| A saved model has pending validation | Language diagnostics, Reasoner availability, source and imported namespaces | Wait for synchronization, examine the saved document markers and use **Validate now** if needed. |
| A project app still shows old behavior | The managed local copy may be newer than project source | Synchronize it, stop the running instance, then choose **Run saved application**. |
| A service is reachable but an action is disabled | Operational state, your permissions and advertised capabilities | Inspect the selected instance's dashboard and recent notifications. An available connection alone cannot execute the task. |

If a submission or workflow transition loses its reply, inspect saved state and activity history before retrying. This is especially important when the action creates a twin or advances a review. Repeating the action can create a second result.

When reporting a problem, include the Modeler build, the service identities and versions, the focal twin, the action, its time, and the activity or validation diagnostic. A short log excerpt from the relevant service helps connect client symptoms to the server event. Leave credentials and certificate contents out of the report.
