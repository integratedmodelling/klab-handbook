# Worldview ontologies

A worldview ontology (`.kwv`) gives a community a shared way to distinguish what can be observed. An ontology declares concepts and relationships. A model in another project can then use those declarations to say what a measurement means.

## Read a declaration

This abbreviated hydrology example introduces a process. It depends on the named concepts being present in the imported worldview.

```text
ontology hydrology
    using imod
    in domain imod:Knowledge of imod:Hydrosphere
    version 1.0
;

process WaterFlow
    "Movement of water through a hydrological system."
    is imod:Process
;
```

The preamble names the ontology, its imports, domain and version. The `process` statement introduces `hydrology:WaterFlow`. A quality can additionally declare its bearer. An identity can specify an authority binding, allowing a governed external vocabulary to identify an observation more precisely. [Authority bindings](../../modeling/authorities.md)

Before proposing a concept, inspect the existing hierarchy and try a real example and a counterexample. Verify that a model using the term would be eligible in the intended case and would be distinguishable in the other. Save and review the ontology through the owning project. A reviewed source becomes available to users when the services load and accept the corresponding worldview. [Review a contribution](../../modeling/review.md) · [Reasoner](../services/reasoner/index.md)

[Full language guide](https://github.com/integratedmodelling/klab-services/blob/8737d5e1f7b5301bbaee8c6cdf8a1936a607116d/docs/ONTOLOGY_LANGUAGE.md) · [Worldview grammar](https://github.com/integratedmodelling/klab-languages/blob/60ad63e36d2930bf5afea853271133a7ac83e2b8/org.integratedmodelling.languages.worldview/src/org/integratedmodelling/languages/Worldview.xtext)
