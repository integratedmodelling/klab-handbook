# Choose a k.LAB language

Start with the contribution you intend to make. A watershed study can use several languages without asking every participant to write in all of them.

| I want to… | Use | Where the result is used |
| --- | --- | --- |
| Say what I want to observe | [Observable expressions](observables.md) | The Modeler composer, model outputs and dependencies, ontology clauses and semantic literals. |
| Define a scientific concept or its relationship to another concept | [Worldview ontology language](worldview.md), `.kwv` | A worldview project reviewed by its domain community and interpreted by the Reasoner. |
| Declare how data or a computation supplies a quantity | [k.IM](kim.md), `.kim` | A model namespace published through Resources and considered by the Resolver. |
| Specify how a class of requests can be explained | [Observation strategies](strategies.md), `.obs` | A worldview strategy document used by the Reasoner and Resolver. |
| Make a twin, user or application respond to an event | [k.Actors](kactors.md) | A project behavior, script or application executed by the appropriate host. |

For a rainfall map, the ontology defines the quantity, a model describes what a data product measures, and a user requests an observation for a particular watershed. A behavior can respond when an event occurs. These contributions share an observable syntax and can be versioned separately.

A document can parse successfully while using an unknown concept, an unavailable resource or a method that cannot run at the requested scale. First check the syntax in the editor. Then validate against the intended worldview and project, and try an observation within the method's coverage. [Project validation](../../modeling/projects.md#edit-validate-and-publish)
