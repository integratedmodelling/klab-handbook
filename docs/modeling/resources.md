# Import and publish a resource

A resource is a description that a k.LAB service and its adapter understand. For example, an adapter can describe how to read a remote raster coverage, what area and time it covers, and which outputs it provides. The resource URN identifies that description. A semantic model can subsequently declare what a particular output measures.

## Choose the adapter first

Search **Resources** for an existing resource before making a new description. Open a candidate and inspect its identity, geometry, interface, license and authoritative service. The browser can also show resources submitted to the focal twin. **Show published local resources** reveals local copies already published.

Check which adapters the selected service advertises. The geospatial component supports local rasters and GeoJSON, numeric WCS coverages, and WFS feature sources in negotiated GeoJSON or GML formats. For STAC, select an asset to read a numeric raster or vector source. Omitting the asset requests Item footprints. Check the installed component version and the formats advertised by your endpoint. [Adapter parameters](https://github.com/integratedmodelling/klab.component.geospatial/blob/98dc46e04f3d04d6a67a3915fe90ab52a2d69e2f/README.md#resource-adapters) The generators component provides synthetic geographic data for testing. A terrain produced by its fractal generator is a simulated surface, which matters if someone intends to use it as measured elevation.

## Inspect or edit a catalog footprint

In the Resources dashboard, open the resource catalog and select a visible resource. Use the footprint preview to inspect where the resource advertises spatial coverage. If you have write access and need to correct its descriptor, edit **Geometry** and inspect the resulting preview before saving. For a service-backed coverage, compare the bounds, coordinate reference system and time extent with the provider's metadata. A descriptor edit changes what k.LAB records about the resource. Check a sample value or completed observation separately to establish what the provider actually returns.

## Create and check the description

1. Choose **Create a new resource**, select its hosting service and adapter, and provide the requested identity. Attach files or fill in the endpoint parameters required by that adapter.
2. Review **Geometry** for the spatial and temporal extent. Apply each geometry or time edit with its section control. In **Interface**, check the output type, attributes, keys and optional fields.
3. Complete the adapter parameters, descriptive metadata, license and supporting files. Review required-field and validation messages. Select **Create resource** and inspect the submitted result.
4. For an existing resource, use **Save new version** and wait for confirmation. **Update temporary data** has its own purpose and is available only where the service supports it.

**Import resources in batch** can submit several compatible inputs. Review the outcome for each item. A successful import of one file says nothing about another file's projection, schema or availability.

## Publish and reuse it

Save the local resource, then open **Publication** and choose an eligible destination. Provide an intended editor if requested and confirm. Check the authoritative service and returned resource identity. The local published copy becomes protected. Use **Edit published local copy** to start a deliberate revision where permitted.

Manage access through **Permissions** and **Update permissions** if you have administration rights. Link a codelist in the description when the dataset uses one. The underlying authority entries must already resolve in the intended binding. Try the published resource from an identity with the expected access, then use its URN in a model and verify a result within its coverage. [Use a codelist](authorities.md) · [Expose the resource through k.IM](models.md#expose-a-resource-through-kim)
