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
| `observing … named …` | Request a dependency by meaning. An optional alias gives it a local name in the model. |
| A scenario namespace | Offer alternatives selected under the applicable scenario. State which scenario was active when reporting a result. |

## Refer to an observable by name

For a simple observable, drop the namespace and write the local concept name in lower case with underscores between words. `hydrology:StoredVolume` gives `stored_volume`. This works for an output or an input, both as an explicit action target and inside a scalar expression. The unit is separate from the name.

Writing `hydrology:StoredVolume named storage` gives the port the local identifier `storage`. Use a lower-case letter first, followed by lower-case letters, digits or underscores. Give distinct aliases to inputs with the same local name from different namespaces, or to two observations of the same quantity with different bearers or units. A compound observable includes its semantic qualifiers in its derived name. An alias such as `storage` gives the formula a stable, usable identifier. Within a scalar expression, `self` also refers to the first output.

## Choose a model action

| Clause | What it means |
| --- | --- |
| `set to [value]` | Evaluate the value at each state of the first quality output. For `hydrology:WaterBalance`, the explicit form is `set water_balance to [value]`. |
| `set storage to [value]` | Evaluate the expression at each state of the declared target quality. A process can use this for a quality it affects or creates, listed among its outputs or `observing` dependencies. |
| `do [action]` | Invoke a procedure once for the whole action, normally in a process. It returns no value. A bare `[action]` in clause position is also procedural. |
| `integrate storage as [rate]` | In a process, integrate a rate of change over time at each state of the named target quality. The rate must have units compatible with the target quantity per unit time. |

For example, suppose water routing affects the stored volume in a reservoir. The following process assigns the next volume provided by another model.

```text
model hydrology:WaterRouting, hydrology:StoredVolume named storage
  observing hydrology:NextStoredVolume named next_storage
  set storage to [next_storage]
;
```

If the input instead supplies net inflow in m³/s, the corresponding rate clause is `integrate storage as [inflow_rate]`, with the input declared `hydrology:NetInflowRate named inflow_rate`. A constant inflow of 2 m³/s for 10 s adds 20 m³ to that state's prior storage. Assigning the number 2 directly would express an entirely different quantity.

**Current execution support.** Scalar assignments run over the target geometry. Inline procedures and inline rate integration require executors that the current Runtime does not provide. The grammar accepts an `on` phase or event prefix on `set`. A bracketed expression *before* `as` in a model head supplies a value. Clause position determines how brackets are interpreted.

Exercise the model in Modeler with a known subject, then request its observable to check discovery. [Worked water-balance model](../../modeling/models.md#declare-a-computations-inputs) · [Resolver](../services/resolver/index.md)

[Full language guide](https://github.com/integratedmodelling/klab-services/blob/develop/docs/KIM.md) · [Kim grammar](https://github.com/integratedmodelling/klab-languages/blob/60ad63e36d2930bf5afea853271133a7ac83e2b8/org.integratedmodelling.languages.kim/src/org/integratedmodelling/languages/Kim.xtext) · [Groovy expression reference](https://github.com/integratedmodelling/klab-services/blob/develop/docs/EXPRESSIONS.md)
