# k.LAB Handbook

Suppose you need elevation across a study region. A dataset search starts with a list of files. In k.LAB you can start with the question itself. Specify the meaning of elevation in your project's vocabulary, identify the region and scale, and ask for an observation. k.LAB can discover suitable data and models, run the computation and keep the result with a record of how it was produced.

This first edition covers the k.LAB 1.0 services stack and the Modeler workbench. The observations you can make depend on your worldview, the knowledge available to your services and your access to it.

## Make an observation

Begin by setting up your identity and checking the services. The first exercise takes you from a workspace asset to a result in a digital twin. You can use a subject and quality already available in your own project. [Set up Modeler](guide/setup.md) · [Make your first observation](guide/observations.md)

## Understand a result

A result carries a meaning, a context and a history. Use the Worldview explorer to understand the meaning, then use the twin to inspect the geometry, values, contributing activities and dataflow. [How k.LAB chooses a method](guide/resolution.md) · [Read a result and its provenance](guide/results.md) · [k.LAB terms in context](guide/glossary.md)

## Contribute data or knowledge

A resource describes what an adapter can read. A semantic model tells k.LAB what that resource or a computation can measure. You can publish and review these contributions independently. [Import a resource](modeling/resources.md) · [Write a semantic model](modeling/models.md) · [Review a contribution](modeling/review.md)

## Develop with Java

Build a client against the public Java contracts, submit a quality for a subject in an existing twin, or extend a service with a component. The client example includes its Maven project and source. [Set up a Java client](developers/java.md) · [Package a component](developers/components.md)
