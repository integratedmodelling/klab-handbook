# Use an authority and its codelists

An authority gives an external identifier a precise meaning in a worldview. A provider can be installed once and bound more than once, for example to two editions of a statistical classification. The worldview chooses a local binding name and the identity concept that anchors it. Start with that binding whenever you need a species, soil class, chemical compound or map legend entry.

## Choose an identity in Modeler

1. Open the observable composer and select **Authorities**. Choose a searchable local binding from your loaded worldview.
2. Type at least two characters. Narrow the results by catalog, rank or codelist when the binding offers that filter. Read the selected entry's documentation, including its canonical code and edition.
3. Press **Enter** or double-click to insert it. If the identity has an approved codelist name, the swap control lets you display the alias or the raw code. Copy the declaration you intend to use. The composing Reasoner needs the same binding to insert the result.

For example, the soil provider can bind as `WRB` with its `groups` codelist mapped to `soil.groups`. Under that configuration, `soil.groups:Luvisol` and `WRB:LV` refer to the same generic Reference Soil Group. A qualified soil expression may carry additional distinctions. Preserve the original field classification alongside the normalized code.

## Browse a catalog or codelist

Open the Reasoner dashboard and select an authority in **Authorities**. In the search panel, select a **Catalog or codelist**. With a selection in place, leave the search text empty to browse entries, or enter a name, code or alias to narrow the results. Membership labels identify the catalogs and codelists that contain an entry. Use the canonical identity and edition when recording a result.

For LAND crosswalking, some worldview bindings offer reviewed **Harmonized meaning** profiles, such as persistent inland open water or persistent land snow or glacier ice. These are opt-in comparisons under stated common evidence. A projection must match the pinned catalog, provider version, source edition, code and native rule. **Unknown** means the comparison lacks evidence or a matching pin. An assumed comparison does not establish that a raster cell satisfies the profile. Keep the original legend identities with your inputs.

## Know which identifier to keep

| Provider | Example and interpretation |
| --- | --- |
| Taxa | The binding pins a Catalogue of Life Extended Release in ChecklistBank. Search by scientific or vernacular name, then keep the dataset key and accepted taxon code together. A synonym can resolve to its accepted taxon. A code in one release has no automatic equivalence in another. |
| Chemical identities | PubChem supplies compound IDs and ChEBI supplies ontology families. In the chemical provider, water resolves to `CID:962`; a hydrocarbon family such as `CHEBI:24632` carries a different kind of meaning. A search suggestion alone does not choose the chemical entity. |
| UN statistical classifications | Each binding selects a Caliper SKOS scheme. Use an edition-specific catalog for comparisons across studies. In M49, more than one canonical URI can carry the same notation. Inspect the URI even for a familiar label such as Spain. |
| WRB soils | The bundled WRB 2022 fourth edition with the September 2024 corrections supports offline normalization of groups and qualifiers. The configured `groups` codelist exposes the 32 generic groups. Normalization checks WRB naming and qualifier rules. Diagnosing a soil still requires its observed profile. |
| LAND | A catalog entry identifies a source legend record. A pattern or expanded rule describes evidence for comparing meanings. A mapping between CORINE and WorldCover classes requires compatible ground footprints and reference periods. An unknown comparison records insufficient evidence. |

## Keep the binding with the data

Record the provider, worldview-local name, catalog or pinned release, and canonical ID when annotating a column or map legend. A human-readable label makes the data easier to review. A canonical ID and edition let another analyst recover the intended identity. If the provider is unavailable, the term is ambiguous or the release changed, retain the original value and resolve the discrepancy before publishing the annotation. [Build an authority provider in Java](../developers/authorities.md)
