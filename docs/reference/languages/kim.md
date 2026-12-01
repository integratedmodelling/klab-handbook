# k.IM models and embedded expressions

A k.IM namespace (`.kim`) tells k.LAB how an observation can be obtained. One model can expose the meaning of an existing source. Another can describe a computation and request its inputs by meaning.

```text
namespace examples.hydrology
  using imod, earth, hydrology
  version 1.0
;

model public.data:hydrology:climate:rainfall
  as hydrology:RainfallVolume in mm
;
```

The namespace organizes the declaration. The resource URN identifies a source and the `as` clause states its semantic output. The URN is illustrative. Substitute a resource available on your Resources service and verify its physical unit and time support before publishing the association.

| Construct | Use |
| --- | --- |
| `model … as …` | Associate resource-backed output with an observable. |
| `observing … named …` | Declare semantic dependencies and give them local names for a computation. |
| A bracketed expression | Compute with the bound names. An embedded Groovy expression runs with the bindings supplied by its host. Check the meaning, unit and availability of every input. |
| A scenario namespace | Offer alternatives selected under the applicable scenario. State which scenario was active when reporting a result. |

An expression such as `[precipitation - evapotranspiration]` requires bindings for both quantities on compatible time intervals. A custom function also requires its implementation on the executing services. First exercise the particular model in Modeler, then request the observable to check that it can be discovered. [Worked water-balance model](../../modeling/models.md#declare-a-computations-inputs) · [Resolver](../services/resolver/index.md)

[Full language guide](https://github.com/integratedmodelling/klab-services/blob/8737d5e1f7b5301bbaee8c6cdf8a1936a607116d/docs/KIM.md) · [Kim grammar](https://github.com/integratedmodelling/klab-languages/blob/60ad63e36d2930bf5afea853271133a7ac83e2b8/org.integratedmodelling.languages.kim/src/org/integratedmodelling/languages/Kim.xtext) · [Groovy expression reference](https://github.com/integratedmodelling/klab-services/blob/8737d5e1f7b5301bbaee8c6cdf8a1936a607116d/docs/EXPRESSIONS.md)
