# Resolver configuration

The Resolver reads `services/resolver/resolver.yaml`. Its `rankingStrategy` maps criterion names to integer priorities and supplies the default comparison policy for eligible models.

| Example criterion in the default configuration | What it compares |
| --- | --- |
| `im:lexical-scope` | How the candidate relates to the relevant lexical scope. |
| `im:semantic-concordance` | How closely its meaning matches the requested observable. |
| `im:time-coverage` and `im:space-coverage` | Temporal or spatial coverage relevant to the request. |

Positive numbers enable a criterion. Smaller positive numbers are considered earlier. Zero or negative values disable the criterion, and ties use criterion-name order. These priorities describe an ordering. They are never added together to form a weighted score. Semantic compatibility is still required when a semantic ranking criterion is disabled.

A `ResolutionNamespace` constraint can select the resolution criteria of the corresponding k.IM namespace. An empty namespace policy leaves the service defaults in effect. The effective policy applies to the candidates in that comparison, which matters when a model's inputs are resolved in a different namespace. To compare a policy change, repeat a known question with the same subject, observer, scale, inputs and visible assets, then inspect the selected dataflow. [Common configuration](../index.md#configuration) · [Resolution guide](../../../guide/resolution.md)

[Configuration fields and defaults](https://github.com/integratedmodelling/klab-services/blob/8737d5e1f7b5301bbaee8c6cdf8a1936a607116d/klab.core.services/src/main/java/org/integratedmodelling/klab/services/configuration/ResolverConfiguration.java)
