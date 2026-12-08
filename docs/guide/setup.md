# Set up k.LAB Modeler

You need a user certificate, access to a project, and services that can interpret and execute its knowledge. An accessible remote stack can serve the observation exercise. Running a local behavior or project web application also requires a local Runtime.

## Install the workbench and authenticate

1. Download the installer for your platform and launch **k.LAB Modeler**. [Modeler installers](https://products.integratedmodelling.org/klab-ide/develop/download.html)
2. Sign in to the Hub, or register an account, and download your user certificate. [k.LAB Hub](https://integratedmodelling.org/hub)
3. In Modeler, open the user-profile button on the navigation rail. Stop any local services and auxiliary processes and wait for shutdown to finish.
4. In **User information**, drop the downloaded file onto **Drop a new klab.cert certificate**. Use one readable file whose name starts with `klab.cert`.
5. Wait for **Certificate installed. Authenticated as** and verify the username. This identity determines which projects and twins you can see. Replacing the identity clears your focal twin selection.

## Check the services for your task

Open the service buttons in the lower navigation rail. If several instances are connected, look at the selected instance and its operational status. A reachable service can still be starting or lack a loaded worldview.

| To do this | Check this service |
| --- | --- |
| Open a project, resource or saved model | **Resources** has the asset and grants your identity access. |
| Explore concepts or compose a request | **Reasoner** is operational with the project's worldview loaded. |
| Find a method for an observation | **Resolver** has access to the relevant Reasoner and Resources services. |
| Host a twin and execute an observation | **Runtime** is operational and permits your task. |

For a local stack, open distribution management using the download button. **Synchronize** the selected binary distribution, then use **Verify integrity**. To switch builds, stop local services, choose **Make current** and wait for **Current**. Start the selected build with the power control and wait for the services you need.

To check the stack or run a script from a terminal, use the `klab` launcher included with Modeler. [Command line](cli.md)

## Find a starting asset

Open **Workspaces**, choose an accessible workspace in the section browser, and expand a project in the right-hand tree. Double-click a model or observation definition to open its source. Use the **Knowledge Inspector** to check what it describes. For the exercise, find a definition that establishes a subject such as a study region, and a model or quality applicable to that subject. A project maintainer can identify a pair with known coverage.

You are ready when your username is correct, the four services are operational, and you can open the project assets. [Make your first observation](observations.md)
