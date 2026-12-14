# First edition source record

Reviewed on 1 December 2026 for scientists, modelers and Java developers working with the k.LAB 1.0 stack. The first exercise uses a subject and an available quality chosen from the reader's own project. It assumes access to an operational stack and an appropriate worldview. The rainfall and water-balance listings are language examples with deployment-specific terms and resource identifiers.


## Direct project deployment review

This focused pass gives direct deployment its own first page in Digital twins,
with entry points from the twin overview, command line and topology guide. It
keeps the existing topology and template URLs.

| Reader task | Owning evidence |
| --- | --- |
| Prepare and initialize one case | Services `docs/DIGITAL_TWIN_DEPLOYMENT.md`, `docs/DIGITALTWINS.md`, `DigitalTwinDefinition`, `DigitalTwinInitialization` |
| Preview, deploy and reopen | Services `RuntimeDeploymentForm`, `ProjectTwinDeployments`, `TerminalSession` and `TerminalTwinDeployment`; IDE `WorkspaceEditor` and `DigitalTwinSettingsPane` |
| Reuse project models within one twin | Services `TwinDeployment`, `ServiceContextScope`, `PrioritizerImpl`, `ProjectTwinDeploymentTest` and `TerminalTwinDeploymentTest` |

The dependency instructions describe the Services and IDE worktrees. Availability
depends on the installed Runtime and client builds. The basin example illustrates
the workflow and supplies no measured runoff result. Strict MkDocs builds passed for both the handbook and the starter,
and the six harvester tests passed. This focused pass retains the last accepted
inventory for the wider stack.

## Digital twin configurations, 12 December 2026

This focused review adds `digital-twins/topologies.md` and the five original,
editable SVGs in `docs/media/twins/`. The harvester starter supplies the
figures and common examples. This edition also links to the existing pages
for working in a twin, lifetime, Java and the Runtime API. The home page,
first observation and twin introduction lead to the same decision guide.

The public links pin `klab-services` at `8e2be32c0f520ee4653940a967997ea7889a42ad`.
The checkout advanced to `4476edaa0` during review. Its changes to source
event reporting preserve the cross-twin examples here. The IDE evidence
is `klab-ide` at `e290526f4a2995f176b9bd0d07a5556b2ebe14da` with
`DigitalTwinSettingsPane.java` from the worktree, SHA-256
`a2b13000bb3c6692f51ca04a310ed4b53325b896e52418a44872479e3fa5eaeb`.

| Reader task | Evidence reviewed in Services unless indicated |
| --- | --- |
| Decide who sees the next correction and which URL to keep | `docs/DIGITALTWINS.md`, `DIGITAL_TWIN_DEPLOYMENT.md`, `TwinPublication`, `RuntimeTwinPublicationController`, `RuntimeTwinTemplate.vue`, `RuntimeDeploymentForm.vue` |
| Configure the workshop and test isolation or live inheritance | IDE settings pane, `ProjectTwinSettings.vue`, `DigitalTwinDefinition.Template`, `TerminalSession`, `TerminalTwinDeployment`, `ProjectTwinDeploymentTest`, `InheritedRecompute` |
| Connect two studies and refresh or retry | `docs/FEDERATED_TWINS.md`, `FEDERATED_TWINS_IMPLEMENTATION.md`, `ContextScope`, `ClientContextScope`, `TwinComposition`, `RuntimeService`, `ClientTwinCompositionTest`, `FixedHostCompositionRecoveryTest` |
| Follow a storm and control downstream access | `docs/DIGITAL_TWIN_COMMUNICATION.md`, `TWIN_LINK_PERMISSIONS.md`, `FEDERATED_TWINS_OPERATIONS.md`, `CompositionLineage`, `FederatedEvents`, `TwinLinkPolicy`, `TwinLinks`, `TwinDelegation` |
| Use the developer and Runtime reference pages | `ServicesAPI`, `RuntimeTwinCompositionController`, `RuntimeTwinDeploymentController`, `RuntimeService.watchComposition` and the client connection methods |

Both MkDocs sites passed strict builds. Checked local links, anchors, image
paths, source references and rendering at 390 pixels. Compiled the page's
Java helper with JDK 21 and deserialized the three manifest variants with
the Services API. All 17 client composition tests and three Neo4j recovery
tests passed. The two project deployment and restart tests also passed
when rerun with JUnit using temporary class-path manifests. The Windows
Maven run's child JVM could not load the API from its long class path.
UI and CLI labels were checked against source. The regional scenario is
a worked example. No live regional network or Hub accounts were provisioned.

The scoped scan read 14 sources and reported 54 additions, 73 changes
and no removals. The `klab.component.opendata` checkout was unavailable
and previous evidence was retained for `klab.component.geospatial.dioporco`.
Neither supplies this chapter. The accepted inventory stays unchanged
until the other stack changes are reviewed.

## Reconciled edition, 8 December 2026

This review covers 256 added and 128 changed evidence files with no removals.
The scan read 14 source entries. The optional
`klab.component.geospatial.dioporco` checkout was absent, so its accepted
file hashes were carried forward without a fresh review. The canonical
geospatial checkout supports the updated adapter guidance. The `@python`
entry pins the integrated `develop` client at
`10bf052f7488526127f28a8d9fdb4e659569b48a`. Its 214 added records are the
first full inventory of that client in the accepted snapshot.

| Evidence reviewed | Disposition |
| --- | --- |
| Services, IDE, and CLI packaging | Updated setup and behavior navigation, CLI operation, resource footprints, workspace discussions and workflow stages. The Resources reference covers database changes, encrypted backups and the five administrator HTTP operations in `ResourcesDatabaseController`. Full-page extensions now appear under service Administration. |
| Services observation tables and twin execution | `digital-twins/tables.md` and `guide/results.md` cover value bands, polygon area and weighted means, and snapshot export. Sources at `klab-services` `9079020b1d36113d86971a97d91fdd2067ed0c09` include `docs/TABLES.md`, `docs/TABLES_IMPLEMENTATION.md`, `SpatialTableReducer`, `TableCellGeometry`, `RuntimeService.readTable`, `elevation_counts.kim` and `regional_terrain.kim`. The source guides carry the full language and API reference. This review covers the tables topic. |
| Worldview, language, and authority evidence | Kept the documented `inherits` versus `implies` distinction and existing model-action examples. Added Reasoner catalog and codelist browsing, LAND profile comparisons with their evidence limits, and the WRB naming boundary. UN, PubChem and Taxa identity guidance remains applicable. Draft crosswalks, authority implementation notes and reference fixtures remain source material. |
| Geospatial, generator, archetype and product evidence | Replaced the stale WFS scaffold claim with the implemented GeoJSON and GML feature path and documented STAC asset selection. The geospatial audit distinguishes implemented adapters from proposed module bindings. The handbook retains the tested component packaging example and describes generated data as synthetic. Generator URN internals, archetype interface revisions and product distribution layout remain in the provider and packaging references. |
| Integrated Python and notebook evidence | Retained the qualified daily STAC and notebook workflows. Added the source-coded versus native keyed raster distinction and linked the verified examples. Remaining SDK surfaces, live stubs, fixtures and parity work stay in the SDK reference. The existing notebook and its receipts continue to describe the exact distributions on which they were qualified. |

The focused checks covered the anonymous CLI status and command help, the
offline keyed GeoTIFF example, the harvester tests, and strict MkDocs builds
of the handbook and starter. The new Resources HTTP methods were checked
against their controller mappings. This review used the owning repositories'
recorded live checks for actor execution, authority search, component
integration and database recovery. It did not repeat those deployment tests.

## Checkouts and reproducibility

The Git revisions below identify the source trees. [inventory.json](inventory.json) records the SHA-256 of every reviewed file as read from its worktree, including local documentation corrections. A later checkout of the same commit can differ from those bytes. For any table row below, look up the named project and path in the inventory to retrieve the precise edition of its evidence. Paths under `docs/` in the first column are relative to the handbook repository. In the evidence column, `services` denotes `klab-services`, and `IDE` denotes `klab-ide`. Symbol names identify the corresponding tracked source file.

| Source project | Branch | Git revision |
| --- | --- | --- |
| klab-services | develop | `6b39d6914fd9665caa0348a1a755feb074e2a299` |
| klab-ide | develop | `3152c43786575c554808f0d4066043b41609afda` |
| klab-languages | develop | `60ad63e36d2930bf5afea853271133a7ac83e2b8` |
| klab.authority.land | main | `260567a0a5bcb25de76346a3081ae78a309d107d` |
| klab.authority.pubchem | main | `5895be88b6c6157d5e25edc3dc7bb8147381c4d0` |
| klab.authority.taxa | main | `0a00a33215ea6a739d2467b56947381ef878bf5f` |
| klab.authority.un | main | `7a5c022fb189c9c9ff410f7b57c4df2a810e149f` |
| klab.authority.wrb | main | `a273cc8e8ecb79839eafc450b1a06da6102c4f45` |
| klab.component.archetype | main | `c8d7086e41a1fd03559960baf27ef834eb39840f` |
| klab.component.generators | master | `eddb246bfbd017da81892008a5d2e8ee12f8ba6b` |
| klab.component.geospatial | main | `8693296fa6a9ad68add6a363f2db55896b198168` |
| klab.component.geospatial.dioporco | master | `9a410bc1582380102d8d0ca08a247bca64d0e8e1` |
| klab.product | develop | `0c80acb1f16a1d405f888cf99286d6e365293559` |

## Page map

The 2 December 2026 model-clause revision updates `modeling/models.md` and
`reference/languages/kim.md`. The grammar at `klab-languages` commit
`60ad63e` supplies the accepted spellings. The working-tree revisions to
`ModelSyntaxImpl`, `LanguageAdapter`, `ModelActionValidation` and
`DocumentSemanticValidator` supply the parser and validation evidence.
`ObservableSyntaxImpl.codeName`, `SemanticSyntax.ConceptData.codeName` and
`GroovyProcessor` establish the naming rules. `ProcessModelBindings`,
`DataflowCompiler`, `ScalarComputationGroovy` and the occurrence guide
establish the execution boundary. The parser and namespace validator checked
nine model declarations from the guides and starter. The Groovy expression
processor evaluated all five water-balance listings with the two sets of
inputs in the worked example, yielding 7 and 2 for both naming conventions.
Hydrology terms and rates are teaching fixtures. The remaining change to the
Services README links to the published handbook. The corresponding source guides are `KIM.md`, `OBSERVABLES.md`,
`EXPRESSIONS.md` and `OCCURRENCE.md` in the Services checkout.

The follow-up on inline process actions updates the model guide and k.IM reference against the local Services implementation. `ProcedureExecutor` and `CompiledDataflow` establish whole-observation bindings and dispatch. `ScalarComputationGroovy`, `TemporalScalarExecution` and `LocalTemporalWriteSet` establish per-state integration and the prior-state rule. `UnitServiceImpl.temporalDerivative` supplies the per-second convention. `TemporalProcessIntegrationTest` exercises the scheduler, unequal calendar steps, created and affected stock, failed commits and restoration. The reviewed worktree SHA-256 prefixes are `568e3efaf31181bb` for `ProcedureExecutor.java`, `3071fd97093e8aee` for `ScalarComputationGroovy.java` and `17bbcc4c67a21956` for `TemporalProcessIntegrationTest.java`. This focused revision leaves the full harvest open for concurrent changes to the authority, web UI and digital-twin sources.

The 8 December 2026 command-line revision adds `docs/guide/cli.md` and
links to it from Modeler setup and behavior execution. The evidence is the
`klab-services` worktree at `10bf052f7488526127f28a8d9fdb4e659569b48a` and
`klab-ide` at `3d3571a33750dfcc9a7612addaa3da086fc24483`. The reviewed SHA-256
prefixes are `97f2897a5530a9f4` for the CLI README,
`864b3cde3481c823` for `TerminalSession.java`,
`5fe29dcfcf7aa3fb` for `TerminalLogs.java`, and
`8ef294ee3d2cd26f` for `conveyor.conf`. The source and test entries in
`harvest.yml` track the terminal command registry, actor execution and
diagnostics. The installer declaration identifies the `klab` executable.

The focused launcher smoke check ran anonymous `?` and checked the service,
certificate, script, test and diagnostics help. Both the maintained handbook
and the starter passed strict MkDocs builds. This review used the existing
CLI tests for request paths and does not qualify a live stack, a federated
log session or an installer rebuild. Unrelated source changes and the
unavailable `klab.component.geospatial.dioporco` checkout remain in the
pending harvest at that point. The edition reconciliation above records the subsequent full review.

The stack commands were checked against the Services worktree at `d2d1c99cd`, including SHA-256 prefixes `d5ac6d56faab4b93` for `TerminalStackCommands.java`, `1029106a9f66bb6d` for `StackImpl.java` and `c2de7295500664d0` for `StackImplTest.java`. A loopback catalog and temporary local cache exercised listing, verification, installation, repair and deletion. This check covers the local build of the CLI.

The follow-up on build selection and automatic startup uses the Services worktree at `98978dbf9`. The reviewed SHA-256 prefixes are `a11b13716c214aa9` for `TerminalStackCommands.java`, `52570d768719b2c1` for `TerminalSession.java`, and `a5d6ba7dfee5b010` for `EngineImpl.java`. A two-build loopback test checked the selection across CLI invocations. `EngineImplTest` checks that local startup uses the saved build, and `KlabCLITest` checks the startup notice.

| Handbook page | Reader task and owning evidence |
| --- | --- |
| `docs/index.md` | Formulate a scientific question. Services `docs/KLAB.md` (“Introduction”), `docs/SEMANTIC_MODELING.md` (“Meaning as the key to knowledge”) and IDE `docs/GETTING_STARTED.md`. |
| `docs/guide/setup.md` | Install Modeler, import a named certificate, select a distribution and open a project. IDE `docs/GETTING_STARTED.md` (identity), `docs/SERVICES.md` (local distributions), `docs/PROJECT.md`; services `CertificateAuthenticationTest` and `docs/SERVICES.md`. The installer responded with HTTP 200 and the Hub required authentication when checked. |
| `docs/guide/cli.md` | Check identity and local services, manage distributions, run k.Actors files or synchronized URNs, and inspect scopes and logs. Services `klab.cli/README.md`, `KlabCLI`, `TerminalSession`, `TerminalStackCommands`, `StackImpl`, `StackImplTest`, `ActorExecution`, `TerminalLogs` and their focused tests. IDE `conveyor.conf`. |
| `docs/guide/observations.md` | Select a twin, observer and individual context, preview geometry and submit. IDE `docs/DIGITAL_TWINS.md` (“Context, observer, and geometry”), `docs/SEMANTIC_COMPOSER.md`, `KlabIDEController`; services `ObservableSubmission`, `ObservableSubmissionTest`, `docs/OBSERVERS.md`. |
| `docs/guide/meaning.md` | Read relationships, choose a declared observable and recognize a missing identity. IDE `docs/WORLDVIEW.md`, `docs/SEMANTIC_COMPOSER.md`; services `docs/OBSERVABLES.md`, `docs/IDENTITY_REQUIREMENTS.md`. |
| `docs/guide/resolution.md` | Explain why two requests can choose different methods or have partial coverage. Services `docs/RESOLUTION.md` (“Model ranking”, “Coverage and references”), `docs/OBSERVATION.md` (“Geometry and Scale contract”), `docs/GRID_COVERAGE.md` (cell centres and missing data). |
| `docs/guide/results.md` | Inspect a value, graph, activity and persistence policy. IDE `docs/DIGITAL_TWINS.md`; services `docs/DATAFLOW.md`, `docs/PROVENANCE.md`, `docs/PERSISTENT_TWINS.md`, `RuntimeTwinMap.vue`, `TwinGraphView.vue` and `Persistence`. Figure details below. |
| `docs/guide/troubleshooting.md` | Locate a failure at authentication, discovery, submission, resolution or display. IDE `docs/TROUBLESHOOTING.md`, `docs/REMOTE_LOGS.md`, `docs/SERVICES.md`; services `docs/OBSERVATION.md`, `docs/RESOLUTION.md`. Deployment-specific logs and user credentials stay at the source. |
| `docs/guide/glossary.md` | Distinguish the question from its result, bearer, extent and origin. IDE `docs/GLOSSARY.md`; services `docs/OBSERVATION.md`, `docs/RESOLUTION.md`, `docs/PROVENANCE.md`. |
| `docs/modeling/projects.md` | Edit and validate knowledge, inspect user-visible diagnostics, synchronize and check publication. IDE `docs/PROJECT.md` (“Understand validation”, “Work with Git”); services `docs/RESOURCES.md`, `docs/ADMISSION.md`. |
| `docs/modeling/models.md` | Connect data to a meaning, name computation inputs and align a grid. Services `docs/KIM.md` (namespace, resource and water-balance model examples), `docs/SEMANTIC_MODELING.md`, `docs/GRID_ALIGNMENT.md` (“Installation, IDE and API”); IDE `docs/DIGITAL_TWINS.md`. |
| `docs/modeling/resources.md` | Create, validate, version and publish a description. IDE `docs/RESOURCES.md` (“Create or import”, “Publish a local resource”); services `docs/RESOURCES.md`; geospatial `WCSAdapter`, `WFSAdapter.encode`, `StacAdapter`, `StacEngine`; generators `TerrainGenerators` and `RandomGeneratorAdapter`. |
| `docs/modeling/authorities.md` | Choose a canonical identity and retain its binding and edition. Services `docs/AUTHORITIES.md`, `docs/AUTHORITY_CODELISTS.md`; IDE `docs/WORLDVIEW.md`, `docs/RESOURCES.md`; the five provider READMEs and their implementation/tests. LAND `docs/ENTRY_IDENTITIES.md`, `docs/MEDIATION.md`, `docs/landcover/`; UN `docs/IMPLEMENTATION.md`; WRB `docs/REFERENCE.md`. |
| `docs/modeling/behaviors.md` | Launch a local k.Actors behavior or project application, save and synchronize a mirror. IDE `docs/BEHAVIORS.md`, `docs/APPLICATIONS.md` (“Save and rerun changes”); services `docs/AGENTS_REFERENCE.md`. |
| `docs/modeling/review.md` | Find assigned work, substantiate a decision and check acceptance. IDE `docs/WORKFLOWS.md`, `docs/PROPOSAL_REVIEW.md`; services `docs/WORKFLOWS.md` (“Participants and authorization”), `docs/ONTOLOGY_REVIEW_REVIEWING.md`, `docs/workflows/PROPOSAL_REVIEW_CONTRACT.md`. |
| `docs/developers/java.md` | Select matching artifacts and initialize an application-owned Engine. Services root, API and common POMs; `docs/MAVEN.md`, `docs/SCOPES.md`, `CommonConfiguration`, `EngineImpl.authenticate/boot/shutdown`, `UserScope`. |
| `docs/developers/observations.md` and `docs/examples/observation-client/` | List accessible twins, reconnect to a saved configuration, scope a quality, submit and inspect the future. Services `RuntimeClient`, `ClientUserScope.connect`, `ClientSessionScope.createContext`, `ContextScope.within`, `ClientContextScope.close`, `ObservationBuilderImpl`, `DigitalTwin.Configuration`, `ResourcePrivileges`, `Persistence`, `ModelerImpl`, `ObservableSubmission`; the client scope, transport and Modeler tests listed in the inventory. |
| `docs/developers/components.md` | Generate a library, package the classified KAR and check discovery. Services `docs/COMPONENTS.md`, `docs/MAVEN.md`, `ComponentRegistry`, `ComponentIOLibrary`; archetype README, root POM, `archetype-metadata.xml`, generated POM and `ExampleLibrary`; generators `TerrainGenerators`; `klab.product/PackageComponentMojo` (default output and attached artifact). The two geospatial POMs identify the same artifact. |
| `docs/developers/authorities.md` | Implement independent bindings and normalize identities. Services `api/services/Authority.java`, `docs/AUTHORITIES.md`, `docs/AUTHORITY_CODELISTS.md`; archetype `ExampleAuthority`; WRB README (“Bind the authority to a worldview”), `WRBAuthority`, `WRBAuthorityTest`, `WrbExpressionTest`; sibling Taxa and UN providers for release-scoped identities. |

## Landing page, digital twins and reference expansion

The expanded edition keeps the first-observation and results URLs and adds the following evidence to the page map. In each service directory, `index.md` covers the service's responsibilities and user workflow, `api.md` covers the public client contract, `configuration.md` covers configuration and `web-api.md` covers HTTP.

| Page or page family under `docs/` | Evidence used for this edition |
| --- | --- |
| `index.md` | Services `docs/KLAB.md` (scientific interoperability, governance and the four services) and `docs/presentations/SEMANTIC_COMMONS.md` (question, context and evidence); IDE `docs/GETTING_STARTED.md` and `docs/DIGITAL_TWINS.md` for the first actions. |
| `digital-twins/index.md`, `working.md`, `lifetime.md` and `guide/results.md` | IDE `docs/DIGITAL_TWINS.md` (creation form, focus, observer, activities and graph); services `docs/DIGITALTWINS.md`, `docs/PERSISTENT_TWINS.md`, `docs/PROVENANCE.md`, `Persistence`, `RuntimeTwinViewController` and the map and graph components. The first edition covered the proposal in `docs/DISTRIBUTED_TWINS.md`. The 12 December review above covers the implemented configurations. |
| `digital-twins/agent-based-modeling.md` | Bind an observer, create a coordinating twin, discover a recipient, acknowledge a modeled storm and recover state. Services `docs/AGENTS.md` §10.1, `docs/KIM.md` §11, `docs/PERSISTENT_TWINS.md` (context and observation bindings), `docs/AGENT_COMMUNICATION.md` (events, contact and live verification). See the scoped verification below. |
| `reference/languages/index.md`, `observables.md`, `worldview.md`, `kim.md`, `strategies.md`, `kactors.md` | The five `klab-languages` Xtext grammars and generator registrations; observation `SYNTAX.md`; services `docs/OBSERVABLES.md`, `ONTOLOGY_LANGUAGE.md`, `KIM.md`, `EXPRESSIONS.md`, `OBSERVATION.md`, `AGENTS.md` and `DATAFLOW.md`. `ProjectStorage.ResourceType` and `DocumentTemplates` establish the behavior filename conventions. Language development notes on consequences and durations remain background for this introductory reference. |
| `reference/scopes.md` | Services `docs/SCOPES.md`, the public service, user, session and context scope interfaces, `ClientUserScope`, `ClientSessionScope`, `ClientContextScope`, and the Runtime controller's context and session bindings. |
| `reference/services/index.md` | Services `docs/SERVICES.md`, `docs/KLAB.md` (four operational services), `KlabService.Type`, `ServiceStartupOptions`, `BaseService.getConfigurationDirectory`, `Setting`, `ServicesAPI`, `KlabServiceController`, `KlabAdminController`, `KlabJobController` and `ServiceSecurityConfiguration`. OpenAPI availability is deployment-dependent. |
| `reference/services/resources/` | `docs/RESOURCES.md`, `ResourcesService`, `ResourcesConfiguration`, `WorkspaceManager`, `ResourcesProvider`, `ResourceCRUDController` and `ServicesAPI.RESOURCES`. The catalog and full-asset contracts differ; access and supported projections depend on the caller and provider. |
| `reference/services/reasoner/` | `docs/REASONING.md`, `docs/AUTHORITIES.md`, `Reasoner`, `ReasonerService`, `ReasonerConfiguration`, `Setting.RELOAD_WORLDVIEW`, `ReasonerController` and `ServicesAPI.REASONER`. |
| `reference/services/resolver/` | `docs/RESOLUTION.md` (strategy search, ranking and coverage), `Resolver`, `ResolverConfiguration.rankingStrategy`, `ResolutionCompiler`, `ResolverService`, `ResolverController` and `ServicesAPI.RESOLVER`. The planning job returns a dataflow. |
| `reference/services/runtime/` | `docs/DIGITALTWINS.md`, `docs/PERSISTENT_TWINS.md`, the API and implementation named `RuntimeService`, `RuntimeConfiguration`, idle settings and consumers, `RuntimeServerController`, `RuntimeTwinViewController` and `ServicesAPI.RUNTIME`. The scoped submission job returns an observation. |

## Illustration and source corrections

The 2 December 2026 revision to `reference/languages/worldview.md` traces the implicit process type to `Process` in `imod/src/imod.kwv` and the temperature bearer to `WaterBody` in `imod/src/earth.kwv`, both at `7670bbf596d455f2733ebf28b446c7bf26e8f5d2`. The services ontology and observables guides and §7.4 of the LLM domain context pack distinguish a keyword's root binding from a narrower parent and a bearer-qualified expression. The edition inventory tracks both worldview files. Hydrology names in this example are illustrative.

The predicate section of `reference/languages/worldview.md` follows the working-tree
contracts in Services `docs/ONTOLOGY_LANGUAGE.md` §7.3 and §7.7 and
`docs/CONSEQUENCE_ENGINE.md` (Implication). The sibling `Worldview.xtext`,
Services `AttributedPredicateInheritanceTest` and LAND
`AttributedPredicateComparisonTest` cover the syntax, named parents and
directional mediation cases.

The figure and editable drawing in `docs/media/` reproduce the services sources `docs/presentations/diagrams/semantic-observation-cycle.drawio.png` and `.drawio`. The adjacent license is the original services `LICENSE.txt`. The erosion study illustrates the observation cycle. It does not report a live measurement.

The canonical geospatial README now identifies its own repository and snapshot artifacts. Its WFS entry describes the incomplete encoder verified in `WFSAdapter.java`. The alternate checkout's README now identifies the geospatial artifact and upstream repository. Their corrected README digests begin `6451dd2adddb22da` and `aac01dc4cadd13cb` respectively. The two checkouts were reviewed separately. The public handbook uses the canonical implementation to describe supported operations.

The component exercise generated unwanted starters when Maven chose an older archetype generator. Pinning the 3.4.1 generator honored every inclusion flag. The example also revealed that the packaging plug-in writes a JAR to `target/` and attaches it as a classified Maven KAR. The services Maven guide, component archetype README and product plug-in README carry the corresponding corrections. The plug-in checkout is an explicit additional source for future editions.

## Scope of this edition

- User workflows take priority over service internals. Resolver profiling, classifier recovery, admission proofs, OWL translation audits, proposed extensions, storage benchmarks and Spark pilots remain in the services repository. The handbook carries forward the user-visible distinctions they establish, including coverage, missing values and durable results.
- The IDE's developer history, engineering notes and implementation handoffs remain background evidence. User guides and current public contracts govern the published workflow. LAND drafts and integration proposals are historical context for the implemented bindings and catalog behavior.
- Both obsolete documentation sites are excluded. This edition becomes the baseline for subsequent reviews. The initial edition deferred Python pending integration. The December 5 Python and notebook edition below uses the integrated client.
- The Java example uses an existing subject and a service ID supplied by the reader. A live authenticated observation and deployment-specific scientific values require a user's authorized twin, installed knowledge and matching services. The edition's local checks cover compilation, request scope and returned failures. They do not establish remote service availability.

## Verification

### Agent-based modeling, 2 December 2026

The subsection follows the [Services implementation](https://github.com/integratedmodelling/klab-services/blob/e862f5951a346908dd11ba8c34cb61cec3e60b1d/docs/AGENT_COMMUNICATION.md) at `e862f5951a346908dd11ba8c34cb61cec3e60b1d` on `develop`. SHA-256 prefixes of the reviewed inputs are `docs/AGENT_COMMUNICATION.md` (`1d547e130daf81ae`), `ObservationBehaviors.java` (`de78b6ebacd979b3`), `AgentDirectory.java` (`4e41bf3b884a0c1a`), `ContextEvent.java` (`5eb53f0c5be474da`), `tools/validation/ContextBehaviorLiveCheck.java` (`3644a4cb33316f3e`). `CoreActorLibrary` supplies the Context and messaging verbs. `ContextEventJournalTest` covers committed visibility, subscriptions and restart. `EventHandlerSyntaxTest` follows semantic phase selectors through parsing and transport. The six canonical event names agree with the Runtime and its recorded federated restart check. The older membership sentence in `docs/DIGITALTWINS.md` predates the implemented notification. Cohort broadcast remains outside this example.

Four k.Actors listings across the handbook and starter parsed and compiled with the current language bundles and Runtime actor compiler. The k.IM namespace parsed and its binding to `watershed.spotter` survived serialization. In an isolated run with a fixture directory and broker, the coordinator's compiled action sent a warning to observer 13 for storm 93 and received the same event ID that the observer retained. An empty directory left the coordinator at `"none"`, a repeated warning preserved the stored ID, and the starter actor reported the committed event ID. The twin-creation script compiled. The upstream live check supplies the evidence for federated delivery and preserving restart. The binding syntax, event-handler syntax and embedded journal suites passed all 11 tests. The harvester's five tests passed, and strict MkDocs builds checked both the starter and handbook.

This was a scoped review of the binding and communication sources. The accepted full-stack inventory stays at its last comprehensive review. Other concurrent changes remain in the pending scan.

### Initial handbook

MkDocs 1.6.1 built all 18 handbook pages with strict navigation, link and anchor checks. A second check followed local references in the generated HTML, verified anchors, downloads and the figure, and found all 18 pages in the search index. Desktop browser checks followed the first-observation route, searched for provenance and opened its figure. Mobile checks followed the chapter menu and checked the Java page at 390 px.

The sample Maven project compiled on JDK 21 and ran its offline help command. A separate fixture compiled the twin-creation snippet and exercised the sample's actual submission method with a selected subject, retained geometry, a missing subject, an unresolved quality and an exceptional future. Six existing client and Modeler test suites passed all 26 tests using an isolated user profile, including certificate replacement, session creation, observer scope transport, observation-view transport, scope shutdown and Modeler submission.

The documented component generation command produced only `ComponentPlugin.java` and `ExampleLibrary.java`. Maven verification packaged the example. Inspection of the component archive confirmed its plug-in entry point, extension index and library class. Its Maven classifier and type were checked against `PackageComponentMojo` and the registry's lookup code.

### Expanded handbook

The strict MkDocs build indexed all 45 pages. The rendered local links and anchors resolved, including the previous observation and results pages. Browser checks followed the home page into a twin, all sixteen service destinations, search and mobile navigation. The service web tables were checked against the owning Spring controller annotations and path constants; the revision-pinned external source paths resolved in their owning Git revisions.

The installed Services language artifacts parsed the displayed worldview, k.IM, strategy and k.Actors documents and both observable declarations. Scientific evaluation still depends on the loaded worldview, data and user context. Requests to the four default local public status URLs timed out during this pass. The HTTP reference was verified against source; authenticated operations and live deployments were outside this check.

On 2 December 2026 the worldview parser accepted the revised hydrology example. An isolated Reasoner resolved `imod:Process` to `odo:Process` and entailed that both a keyword-only process and a process explicitly naming that alias are subclasses of the same core process. It also entailed that Runoff specializes WaterFlow in the example. The handbook and a freshly initialized harvester site both built in MkDocs strict mode.

### Python developers and notebooks, 5 December 2026

The integrated `klab-services` client at `56c065330f2d68a1b7b866b64fd6854d65e4e189` supplies the public imports, installation metadata, scope and observation workflows, and scientific qualification. Reader paths cover application setup, submitting a scoped observation, reading the result, and running the downloadable notebook. Source receipts include `python-client/pyproject.toml`, `src/klab_client/__init__.py`, `src/klab_client/raster_stack.py`, `docs/applications.md`, `docs/java-parity.md`, `docs/stage-two-series.json` and `tests/live/stage_two_series.py` under that client.

The published inputs are the two small synthetic exports from distribution `develop/202612051251`, geospatial component `98dc46e`. A fresh Jupyter kernel executed the notebook from a reader-style download directory with the installed client, offline and authenticated to the qualified local stack. The offline checks found 18 valid cells per band, preserved a genuine zero, and found the expected distinct daily masks. The live cell created a temporary twin and returned 123.25 m at all three offsets. The source notebook has empty outputs. Single-observation temporal selection failed on that distribution. The follow-up below qualifies the rebuilt Runtime. Independent notebook users can complete both file-based examples without a staging account.

- `staging-bands.tif` SHA-256 `85ccd0935049d112406f085c47511d2c39a9e6a9bc9bf491adfb0d5300bc54c1`
- `staging-dates.tif` SHA-256 `28b2543183c8245a773e7acd14ec41702eebe47fca27687d8678ea620f764682`

This scoped pass covers the Python edition. The full inventory scan also reported unrelated stack changes and retained the previous evidence for the unavailable optional geospatial checkout. The broader inventory remains pending.

The scientific data page now covers selecting daily STAC slices from one observation using the same installed Python client. Services commit `c7a8fd502`, distribution `202612051343`, passed the two daily selections and repeat, the UTC midnight checks, and a single-observation export identical to the existing downloadable file. The previous workaround remains labeled with its distribution. The underlying trial record is `klab-services/python-client/docs/stage-two-stac.json` at `44d389fe2`.

### Notebook installation and launch, 6 December 2026

A fresh Windows PowerShell environment installed the integrated client from `develop` at `81e05f82c5a488160b4836b9adc2119459795d86`, using Python 3.14.3 and JupyterLab 4.6.7. The environment's Python launched the downloaded notebook with `-m jupyterlab elevation.ipynb` and no activation. The JupyterLab notebook route opened, and the server's default Python kernel executed every offline cell over the same protocol as the browser. The bands had 18 valid cells each, the northwest elevations were 0 and 1020 m, and both daily masks matched. This check covered Windows and the offline reader path. The POSIX commands use the corresponding virtual-environment interpreter path. The prior authenticated live-cell result is recorded above.
