# Reasoner service

The Reasoner interprets the worldview that participating services have accepted. It identifies the concepts a declaration denotes, what can bear a quality, which semantic relationships hold and which observation strategies can apply. Modeler uses these answers when a reader explores a concept or completes an observable in the composer.

## From words to a computable question

For a request such as elevation over a watershed, the Reasoner interprets the selected term and its qualifications against the loaded worldview. It can compare a candidate output with the request in its semantic context. A governed external identity, such as a named soil group, is interpreted through its configured authority binding. The same label in another vocabulary may carry a different identity.

The Reasoner establishes semantic compatibility. The Resources service supplies candidate assets, the Resolver checks their dependencies and coverage, and the Runtime produces values for the subject. A valid meaning can therefore be recognized even for a place where no model can deliver a result.

## Check the active knowledge

Inspect the Reasoner's capabilities for worldview ID, consistency and knowledge revision. Record the revision when comparing answers across a worldview update. If a valid-looking term suddenly stops resolving, check that the intended worldview was accepted and that any required authority binding is available before changing the expression.

[Public API](api.md) · [Configuration](configuration.md) · [Web API](web-api.md) · [Choose an observable](../../../guide/meaning.md)

[Detailed service guide](https://github.com/integratedmodelling/klab-services/blob/8737d5e1f7b5301bbaee8c6cdf8a1936a607116d/docs/REASONING.md)
