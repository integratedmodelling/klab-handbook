# Resources service

The Resources service answers “Which knowledge assets can this caller use, and where are they available?” It hosts workspaces and projects, their model and behavior documents, resource descriptions, worldview material and installed components. A *resource* in the narrower sense describes data an adapter can access. A model can associate that resource with a scientific meaning.

## From a project to an observation

Consider a team publishing a rainfall raster. The resource description records the adapter, coverage and access conditions. Its model states which observable and unit the raster supplies. As a modeler, inspect both the resource and the model namespace. As a client, resolve the model to find the required assets and their providing services, then retrieve the definitions you need. A catalog match is a possible source for a computation. The Resolver still checks eligibility and dependencies for the requested subject and extent.

## Publication and diagnosis

A local edit, a validated project revision and a published resource represent different stages. Use the workspace diagnostics to identify an invalid declaration. For missing data, check the resource's identity, authoritative service, adapter, version and visibility under the requesting user. When a project is coordinated through Git, check which revision the hosting service has synchronized. Use a reader with the intended permissions to verify the result after publication.

[Public API](api.md) · [Configuration](configuration.md) · [Web API](web-api.md) · [Import and publish a resource](../../../modeling/resources.md)

[Detailed service guide](https://github.com/integratedmodelling/klab-services/blob/8737d5e1f7b5301bbaee8c6cdf8a1936a607116d/docs/RESOURCES.md)
