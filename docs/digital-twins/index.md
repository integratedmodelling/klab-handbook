# Choose or create a digital twin

A digital twin is the working record for a real or hypothetical system. In a watershed study, the watershed can be a subject, rainfall over it a quality, and a storm an event with a time interval. The twin connects these observations to each other and to the activities that produced them. Its Runtime keeps the graph, stored values and schedule. The worldview supplies the meanings that a scientist can use across different twins.

For a defined case, [deploy a k.IM project directly](project-deployment.md) to prepare one working twin with its initial evidence.

Should colleagues edit one study, each run a private experiment, or combine data from different agencies? [Compare digital twin configurations](topologies.md) using the same basin, two survey teams and a shared storm feed.

## Open an existing study

Open **Digital Twins** in Modeler. Its browser shows the contexts available from connected Runtime services under your identity. Select the study by name and check the host Runtime. Its tab becomes active and the status bar names the **focal twin**. You can keep several twins open. Selecting another tab changes the destination of context-sensitive actions, including a request made from a workspace editor.

If a colleague has shared a study, ask for the hosting Runtime and twin identifier as well as the name. Use the same host when reopening the study. If it is absent from the browser, check your identity, the host's status, access rights and the twin's lifetime. [Access and lifetime](lifetime.md)

## Start a study

1. In **Digital Twins**, use the add button. Give the study a name you will recognize and a description that identifies the question, area and time.
2. Select the Runtime and persistence policy. Review the initial access rights, then choose **Create**. The new tab and the status bar should show the same twin.
3. Establish an individual subject, or use one already in the twin. A new named twin has a place to record work. The subject and its geometry give a dependent quality its scientific context. [Make your first observation](../guide/observations.md)

A context scope is the software handle for working in this twin. Selecting the watershed as context changes where the next observation belongs. It keeps both the watershed and its rainfall in the same study. [Work in a twin](working.md) · [Scope reference](../reference/scopes.md)

A field observer in a watershed can also remember a storm warning and answer the coordinator that sent it. Give an individual that capacity by binding a k.Actors behavior. [Agent-based modeling](agent-based-modeling.md)
