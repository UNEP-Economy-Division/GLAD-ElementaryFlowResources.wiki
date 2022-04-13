# GLAD Nomenclature WG Deliverables 

The following are  project deliverables, which  provide the foundation to improve the data exchange format conversion tool provided in the GLAD online user interface:

0. Transfer elementary flow (EF) list to common GLAD EF mapping format. Formatted EF lists can be found [here](https://github.com/UNEP-Economy-Division/GLAD-ElementaryFlowResources/tree/master/flowlists).

1. Context mapping, to determine the corresponding (as 'default' match and acceptable proxies, the latter hierarchically ordered by proximity level) between environmental compartments and sub-compartments across the EF lists, can be found [here](https://github.com/UNEP-Economy-Division/GLAD-ElementaryFlowResources/tree/master/mapping/contexts).

2. Mapping of‘flowables’, by considering the flow name and the rest of the flow attributes without the environmental compartments. This is mainly applied to flowables associated with some type of ambiguity that might prevent the mapping script from finding an appropriate match based only on the main attributes (flow name, CAS, synonyms, context).

3. Mapping of individual flows, but also splitting or blocking specific flows(applied restrictively to resolve special situations only).

4. Generation of preliminary mapping files, using a mapping script, developed by JRC, that is fed with the information established in the preceding steps. This software tool establishes unidirectional mapping files by applying a hierarchical set of rules to match the flows
between the source-and target-side EF lists in question.

5. Review of preliminary mapping files, by representatives of both the source and target-side EF lists. This step also includes manual modifications as well as the introduction of quantitative conversion factors (e.g., for matched flows with different units, such as energy resources in kg vs. MJ).

6. Further fine-tuning of context mapping and flowables not captured (or which mapping can be improved ) in the preliminary mappings, steps 1-5 can be repeated iteratively, with a progressive level of refining until a final mapping with a reasonable level of coverage is achieved.

