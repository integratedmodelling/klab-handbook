# Runtime configuration

The host loads `services/runtime/runtime.yaml` in the k.LAB work directory. On startup it reads `graphDatabaseUrl` to connect its Neo4j knowledge graph over Bolt. Clients reach the Runtime through its separate HTTP service root. The YAML field `numericStorageType` sets the default numeric storage type, which the provider advertises in its capabilities. The choice of persistence for a particular twin belongs to its own `DigitalTwin.Configuration`.

| Runtime setting | Effect |
| --- | --- |
| `DIGITAL_TWIN_TIMEOUT_MINUTES` | Idle threshold for a twin created with `IDLE_TIMEOUT`. The declared default is 60 minutes. |
| `DIGITAL_TWIN_REINITIALIZATION_TIMEOUT_MINUTES` | Idle threshold for resetting a twin created with `REINITIALIZED_ON_TIMEOUT`. The declared default is 120 minutes. |

Inspect the effective settings on the actual Runtime. An idle threshold applies according to the policy selected for the twin. A study created with `EXPLICIT_ACTION` persists until explicit deletion. Changing a client's timeout for waiting on a future has no bearing on the host's retention policy.

When diagnosing an unavailable study, first verify the host and rights, then its retention policy and last activity. When diagnosing an empty map in a visible study, examine the observation's geometry, time state and committed values. These are separate investigations. [Common configuration](../index.md#configuration) · [Choose persistence](../../../digital-twins/lifetime.md#choose-a-persistence-policy)

[Configuration fields and defaults](https://github.com/integratedmodelling/klab-services/blob/8737d5e1f7b5301bbaee8c6cdf8a1936a607116d/klab.core.services/src/main/java/org/integratedmodelling/klab/services/configuration/RuntimeConfiguration.java)
