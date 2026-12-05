# Worldview ontologies

A worldview ontology (`.kwv`) gives a community a shared way to distinguish what can be observed. An ontology declares concepts and relationships. A model in another project can then use those declarations to say what a measurement means.

## Read a declaration

This hydrology example introduces a process, a more specific kind of flow and a temperature measured on a water body.

```text
ontology hydrology
    using imod, earth
    in domain imod:Knowledge of imod:Hydrosphere
    version 1.0
;

process WaterFlow
    "Movement of water through a hydrological system."
;

process Runoff
    "Water flow over land toward a receiving water body."
    is hydrology:WaterFlow
;

temperature WaterTemperature
    is imod:Temperature of earth:WaterBody
;
```

The preamble names the ontology, its imports, domain and version. The `process` keyword gives WaterFlow its fundamental type. The root domain binds `imod:Process` to `odo:Process`, so WaterFlow already inherits that meaning. Runoff names WaterFlow as its parent because every instance of runoff is also an instance of water flow. [Process in the root worldview](https://github.com/integratedmodelling/imod/blob/7670bbf596d455f2733ebf28b446c7bf26e8f5d2/src/imod.kwv#L309-L311)

WaterTemperature keeps its parent expression because `of earth:WaterBody` identifies what bears the temperature. An identity can specify an authority binding, allowing a governed external vocabulary to identify an observation more precisely. [Authority bindings](../../modeling/authorities.md)

## Predicate parents and implications

Use `inherits Parent` to specialize a predicate. If the declaration already
names an `is` parent, `inherits` adds a taxonomic parent. For example, an
attribute can be a kind of both `land:Managed` and `land:Vegetated`.

Use `implies P` when attribution of a predicate should also establish `P`
on the same bearer. After attribution, the consequence engine can characterize
`P of B` in the scope of the actual bearer `B`. LAND mediation can use
an unconditional implication to compare mandatory positive findings about the
same participant and support.

Before proposing a concept, inspect the existing hierarchy and try a real example and a counterexample. Verify that a model using the term would be eligible in the intended case and would be distinguishable in the other. Save and review the ontology through the owning project. A reviewed source becomes available to users when the services load and accept the corresponding worldview. [Review a contribution](../../modeling/review.md) · [Reasoner](../services/reasoner/index.md)

[Full language guide](https://github.com/integratedmodelling/klab-services/blob/develop/docs/ONTOLOGY_LANGUAGE.md) · [Worldview grammar](https://github.com/integratedmodelling/klab-languages/blob/develop/org.integratedmodelling.languages.worldview/src/org/integratedmodelling/languages/Worldview.xtext)
