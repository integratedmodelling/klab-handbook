# How k.LAB chooses a method

Suppose two models advertise elevation. One reads a regional survey and the other reads a global raster. Asking for elevation over your watershed gives the Resolver a meaning, a subject and an extent against which it can consider both methods. Two studies asking for the same quantity can legitimately use different inputs.

## Follow one request

1. **Start with the exact observable.** The worldview determines what the declaration means. The subject, observer, geometry and time further specify the question. A model for a different bearer or a different quantity can be ineligible even if its title looks promising.
2. **Look for an existing observation.** A completed observation that is visible, current and compatible with the request can supply the answer or an input. Record the reused observation when tracing a result to its origins.
3. **Consider eligible models.** For a strategy that calls for a model, the Resolver considers compatible candidates from the projects and services available to the request. Ranking determines which candidates it tries first. A regional survey can still be unusable if the resource is inaccessible, the requested time falls outside its support, or a required input cannot be obtained.
4. **Inspect what ran.** The Runtime records the result and activities. Open **Dataflow** to see the selected method and dependencies, then **Provenance** to examine the recorded sources and activities. To evaluate one model deliberately, drag that model into the same twin and compare it with the original observable request. [Read a result and its provenance](results.md)

## Read coverage at the scale of the question

Coverage describes the part of the requested domain a method or observation can support. In the watershed example, a survey upstream of a confluence cannot by itself explain elevation downstream. A computation requiring both precipitation and evapotranspiration also needs both inputs at the relevant places and times.

For a gridded polygon, k.LAB normally visits cells whose centres lie in the covered shape, including its boundary. Holes retain their boundaries and exclude their interiors. A cell inside the shape may still have a missing measurement. Neither a missing measurement nor a cell outside the domain supplies a value of zero. Compare maps on the same extent, grid, time and unit before interpreting their differences. [Align repeated spatial observations](../modeling/models.md#align-repeated-spatial-observations)

If a request gives partial coverage or no result, check the selected subject, required dependencies, resource access and activity notifications. A successful empty collection can be the correct answer to a question about which objects occur in an area. [Diagnose a failed request](troubleshooting.md)
