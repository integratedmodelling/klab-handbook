# Resolver service

The Resolver plans how to answer an observation request in its actual context. Its inputs include the complete observable, the selected subject and observer, the requested scale, visible knowledge and any resolution constraints. Its principal output is a **dataflow** describing the computations and dependencies the Runtime should use.

## How a method is selected

For a watershed elevation request, the Resolver first checks whether compatible, completed knowledge is already available in the twin. A new computation may be unnecessary. It can then try applicable observation strategies, obtain eligible candidate models from Resources, compare their outputs with the Reasoner and resolve the inputs each candidate needs. A regional survey can rank highly yet cover only one part of the watershed. A model requiring an unavailable input can leave the question unanswered.

Strategy order, candidate ranking and coverage answer separate questions. Strategy order identifies which ways of explaining the request to try. Ranking orders eligible models within a strategy. Coverage records how much of the requested domain the resulting explanation can support. A catalog entry or a high rank alone supplies no values.

## Trace a decision

Inspect the **Dataflow** on the resulting observation. To compare two methods, keep the twin, subject, observer, geometry and time fixed. Record whether you explicitly selected a model or asked for the observable. If no plan succeeds, check the required dependencies and their notifications before interpreting an empty map. [How k.LAB chooses a method](../../../guide/resolution.md)

[Public API](api.md) · [Configuration](configuration.md) · [Web API](web-api.md)

[Detailed service guide](https://github.com/integratedmodelling/klab-services/blob/8737d5e1f7b5301bbaee8c6cdf8a1936a607116d/docs/RESOLUTION.md)
