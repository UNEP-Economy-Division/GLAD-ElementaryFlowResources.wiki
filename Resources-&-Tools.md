# Supporting Resources and Tools

This section provides some additional tools and resources for users who are looking to create their own mappings using the [JRC mapping tool]. 

## Mapping tips
The following section describes different tools and resources to use to improve mapping files. 

### Adding CAS Numbers



### Using a Name_Name matching file
The GLAD Nomenclature WG developed the JRC mapping tool to map files based on flowable names and flow contexts. Flowable names and flow contexts are mapped separately. Examples of flow context mapping files can be found [here](https://github.com/UNEP-Economy-Division/GLAD-ElementaryFlowResources/tree/master/mapping/contexts). Users can make exceptions to established patterns using a Name_Name file. This file overrides the automatic matching. The following are examples of when the use of a Name_Name file is necessary:

1. When the contexts between sources do not map consistently. 

![Inconsistent contexts between sources](https://github.com/UNEP-Economy-Division/GLAD-ElementaryFlowResources/blob/master/wiki/assets/Context_Name_Name.png)


Examples: The FEDEFL uses the context/compartment 'resource/air'  and 'resource/water' to describe gases and liquids extracted from beneath the earth's surface. No other source uses this convention and other sources consistently use 'resource/ground' or another similar context. The automatic mapping tool will map 'resource/ground' from ecoinvent, IDEA and ILCD to 'resource/ground' in the FEDEFL. However, this is incorrect and the flow 'natural gas' in FEDEFL does not exist with a context 'resource/ground'. Therefore, this exemption requires a Name_Name mapping to override the automatic mapping. The mapping tool follows patterns to automatically map flows (flowable name + context) e.g. 'resource/ground' would be mapped to 'resource/ground'. However, in certain circumstances, flows do not follow the set pattern. This is especially true for 'natural gas' and 'crude oil' between the FEDEFL and other sources. This is not the only example of a context from one source to another being misaligned. This also happens between IDEA and ecoinvent in the context/compartment for wood. Idea will use

2. The units between sources do not map consistently.

## Supporting External Documentation

### Known issues Report

### Scientific Publications



