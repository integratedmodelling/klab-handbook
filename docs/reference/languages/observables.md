# Observable expressions

An observable expression identifies the meaning a user wants to realize in a twin. The name before the colon identifies a namespace. In `earth:Elevation`, the local name is `Elevation`. The loaded worldview determines its definition. A unit, bearer or other qualification can narrow the request.

| Expression | How to read it |
| --- | --- |
| `earth:Elevation in m` | Ask for elevation expressed in metres, where the worldview defines that quantity. The selected subject and its geometry identify the study area. |
| `hydrology:RainfallVolume in mm` | Name the rainfall quantity and its unit. Check the time interval before comparing a value with a rainfall rate. |
| `{{ earth:Elevation }}` | Pass the meaning as a value in a position accepting a semantic literal, for example in a behavior. To observe it, submit a request in a twin. |

Use the composer to search for a term and inspect its native bearer and admissible clauses. A well-formed expression for the wrong subject can still give a scientifically inappropriate request. When the observable is ready, submit it in the focal twin and inspect the resulting activity. The observable can be reused in many places. Each observation has its own context, time and history. [Find the meaning you need](../../guide/meaning.md) · [Scope reference](../scopes.md)

[Full language guide](https://github.com/integratedmodelling/klab-services/blob/8737d5e1f7b5301bbaee8c6cdf8a1936a607116d/docs/OBSERVABLES.md) · [Observable grammar](https://github.com/integratedmodelling/klab-languages/blob/60ad63e36d2930bf5afea853271133a7ac83e2b8/org.integratedmodelling.languages.observable/src/org/integratedmodelling/languages/Observable.xtext)
