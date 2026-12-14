# Make your first observation

Use two related questions to learn the workflow. *Which region am I studying?* establishes a subject. *What is its elevation?* requests a quality of that subject. Choose a subject and a quality supported by your own project. The names, dataset coverage and available models come from the connected services.

## Create a working twin

1. Open **Digital Twins** and use the add button. Give the twin a recognizable name and description, choose a Runtime and select a persistence policy. Review the displayed access rights and choose **Create**.
2. Check the twin's name in the bottom status bar. It is now the **focal twin**, the destination for actions in other editors. Selecting another twin's tab changes the destination.
3. In the twin control panel, open **Observers**. Select an available agent. An observer supplies the perspective for a request. Its *perceived* extent is the area it can observe. Its *occupied* geometry describes where the observer itself is located.
4. If a substantial or collective request needs an extent, right-click the observer and choose **Audit / edit observer geometry**. Pan to your study area, choose **Use map view**, check the draft rectangle and choose **Save perceived space**. The rectangle replaces the saved perceived space, so use a new working twin for an experiment. The time extent is preserved.

## Establish the subject

In **Workspaces**, drag your project's subject observation definition onto the twin panel. Examine the receiving preview and its geometry before dropping. Follow the submission in **Activities**, then look in **Observations** for the resulting subject. A collective request can produce several members. Select the particular member that represents your study area. You can also start with an existing eligible subject in a twin you can use.

In the observation tree, select the subject **as context**. The context names the bearer of the next quality. The selected observer remains in effect.

## Request the quality

1. Return to the workspace and drag the applicable quality model or observation definition onto the panel. Alternatively, open the panel's observable composer, choose the quality and accept it.
2. Check the **focal twin**, the **context subject's name**, and the **geometry** in the receiving preview. A neutral prompt means the panel still needs context or geometry. For elevation on a region, the preview should identify that region.
3. Submit the request and open **Activities**. Follow its progress to a final outcome. The resulting observation should appear in **Observations**. Open it and compare its observable, extent and units with the question you asked.

Using a particular model and asking for an observable express different intentions. Dragging a model asks the system to use that model. An observable request allows resolution to choose among compatible methods. Record which route you used when comparing results.

If a quality request cannot start, confirm the subject is still selected. Editing the observer rectangle alone cannot supply the bearer of a quality. If the activity started but produced no result, read its diagnostics before submitting again. [Interpret the result](results.md) · [Diagnose a failed request](troubleshooting.md)

Keep the twin and observation IDs with your study notes so you can return to the same result. [Continue working in the twin](../digital-twins/working.md) · [Choose how long to keep it](../digital-twins/lifetime.md) · [Compare ways to share and connect twins](../digital-twins/topologies.md)

When the question and inputs are ready for a continuing study, [deploy a project for a decision](../digital-twins/project-deployment.md).
