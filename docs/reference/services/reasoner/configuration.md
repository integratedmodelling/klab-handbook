# Reasoner configuration

The Reasoner reads `services/reasoner/reasoner.yaml` in the selected work directory. Its service configuration identifies the instance and can include startup authority registrations. The meanings that users can actually resolve also depend on the accepted worldview supplied through the stack.

A worldview author defines a binding from a local identity name to a provider, its edition and applicable parameters. This belongs in the worldview project. Installing provider code and accepting a worldview that uses it are distinct steps. Verify a known identity through the intended binding after either changes. [Authority bindings](../../../modeling/authorities.md)

For a worldview change, publish the intended knowledge revision through Resources. A Reasoner administrator can use the `RELOAD_WORLDVIEW` action to rediscover and validate the candidate and synchronize authorities. Inspect the reported outcome and then the operational status, accepted worldview ID and knowledge revision. These checks distinguish a received reload request from a worldview that is ready to answer scientific questions. [Common configuration](../index.md#configuration) · [Public API](api.md)

[Configuration fields and defaults](https://github.com/integratedmodelling/klab-services/blob/8737d5e1f7b5301bbaee8c6cdf8a1936a607116d/klab.core.services/src/main/java/org/integratedmodelling/klab/services/configuration/ReasonerConfiguration.java)
