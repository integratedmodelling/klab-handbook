# Runtime service

The Runtime hosts a digital twin and carries out observation work for authorized users. It owns the sessions and contexts on that host, the twin's knowledge graph, stored observation values, activities, provenance and scheduling. A context scope identifies the position in that twin from which an operation is performed.

## From a plan to a result

When a scientist asks for elevation in a study region, the Runtime receives the request for that subject and observer. Resolution can supply a dataflow or identify reusable knowledge. The Runtime binds the required implementations, executes the applicable computations, and records committed results and their relationships. A spatial quality can then be read as a map and, where supported, as point values at a chosen state. The observation ID identifies a result within this twin.

The knowledge graph also contains subjects, relationships and activities. Use **Dataflow** to follow the selected method and **Provenance** to trace the recorded work and inputs. A failure during computation has a different interpretation from a successful observation with no members. Look at the final activity and notifications before reporting either outcome.

## Hosting a continuing study

A twin can outlast the client that opened it. Return to the same hosting Runtime and use the saved configuration and rights. Its persistence policy governs cleanup. Reopening durable data and resuming a simulation that was active during a restart have different requirements. Check the latest committed observations and activity when returning to a study. [Digital twins](../../../digital-twins/index.md) · [Access and lifetime](../../../digital-twins/lifetime.md)

A Runtime can also publish a template for private launches, maintain a live parent for local children or host a composition of independent sources. [Compare the configurations](../../../digital-twins/topologies.md) before choosing a host and deciding which data it should receive.

[Public API](api.md) · [Configuration](configuration.md) · [Web API](web-api.md)

[Detailed service guide](https://github.com/integratedmodelling/klab-services/blob/8e2be32c0f520ee4653940a967997ea7889a42ad/docs/DIGITALTWINS.md)
