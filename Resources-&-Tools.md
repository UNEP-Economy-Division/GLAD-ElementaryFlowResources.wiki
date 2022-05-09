# Supporting Resources and Tools

This section provides some additional tools and resources for users who are looking to create their own mappings using the [JRC mapping tool](http://eplca.jrc.ec.europa.eu/permalink/GLAD_Mapper/GLAD_Mapper.zip). The JRC mapping tool takes the input files and produces a mapping file. The mapping file has additional manual alterations before becoming the finalized version. The following are resources and tools for producing a mapping.

## Mapping tips
The following section describes different tools and resources to use to improve mapping files. 

### Adding CAS Numbers

The working group decided to utilize CAS numbers to assist in the automated mapping process. Some sources updated source flow lists to include CAS numbers. For this purpose, the publicly available database PubChem was used as a source for CAS Numbers. The following API was used to extract the CAS numbers from PubChem.


### Using a Name_Name matching file
The GLAD Nomenclature WG developed the JRC mapping tool to map files based on flowable names and flow contexts. Flowable names and flow contexts are mapped separately. Examples of flow context mapping files can be found [here](https://github.com/UNEP-Economy-Division/GLAD-ElementaryFlowResources/tree/master/mapping/contexts). Users can make exceptions to established patterns using a Name_Name file. This file overrides the automatic matching. The following are examples of when the use of a Name_Name file is necessary:

1. When the contexts between sources do not map consistently. 

![Inconsistent contexts between sources](https://github.com/UNEP-Economy-Division/GLAD-ElementaryFlowResources/blob/master/wiki/assets/Context_Name_Name.png)


Examples: 

A. As in the figure above, the FEDEFL uses the context/compartment 'resource/air'  and 'resource/water' to describe gases and liquids extracted from beneath the earth's surface. No other source uses this convention and other sources consistently use 'resource/ground' or another similar context. The automatic mapping tool will map 'resource/ground' from ecoinvent, IDEA and ILCD to 'resource/ground' in the FEDEFL. However, this is incorrect and the flow 'natural gas' in FEDEFL does not exist with a context 'resource/ground'. Therefore, this exemption requires a Name_Name mapping to override the automatic mapping.  

B. Inconsistent contexts across sources occur between IDEA and ecoinvent in the context/compartment for helium extracted from the earth. Ecoinvent uses the context 'resource/ground', while IDEA uses 'resource/air'. 

These exemptions to the contexts patterns can be corrected by adding them to a Name_Name file. Users can download the Name_Name file template. 


## Supporting External Documentation
The following sources are provided for users to better understand the process and workflow of the GLAD Nomenclature Working Group.

### Methodology and Known issues Report
The [Methodology & known issues report](https://github.com/UNEP-Economy-Division/GLAD-ElementaryFlowResources/blob/master/Documentation/GLAD%20EF%20mapping_deliverable%20D1.3-Method%26common%20issues_FINAL.pdf) was created by the GLAD Nomenclature Working Group to support the mapping files and increase transparency around the mapping. The report describes the methodology used to develop the mapping. It also provides details on issues that the Nomenclature WG came across during mapping and how the issues were handled. The known issues report describes the decisions made by the Nomenclature WG, when addressing a known issue, and is NOT instructions on the best methods for addressing issues. The Nomenclature WG acknowledges that users may wish to solve these issues differently and therefore the report is only describing the methodology used and NOT providing users with instructions on how such issues should be handled. At this time the Nomenclature WG DOES NOT provide guidance on handling mapping issues.

### Nomenclature guidance
The US EPA developed a [guidance](https://cfpub.epa.gov/si/si_public_record_report.cfm?Lab=NRMRL&dirEntryId=341199) document for LCA elementary flow development. This guidance was used to help structure and support the GLAD TW Nomenclature mapping files and methodology.

### Scientific Publications
The following are links to scientific publications associated with the GLAD Nomenclature Working Group.

#### Journal article
The WG is in the process of submitting a journal article to the International Journal of Life Cycle Assessment. Upon acceptance, a link will be provided.

#### SETAC Europe Presentation
The WG is in the process of submitting a presentation on the mapping files to the SETAC Europe conference. Upon acceptance and presentation, the presentation will be added for users to reference.

## Tools

The GLAD Mapper is an ad-hoc tool developed to assist in the creation of mapping files. Two main types of matches are performed by the tool, i) “automatic matches” executed by using the pieces of information of CAS number, flowable name, list of synonyms, secondary CAS as reported in the source and target flow lists) and ii) “manual matches” executed by interpreting the instructions as reported in the “mapping criteria” file. 

The [JRC tool](http://eplca.jrc.ec.europa.eu/permalink/GLAD_Mapper/GLAD_Mapper.zip) is supported by a [guidance](https://eplca.jrc.ec.europa.eu/permalink/GLAD_Mapper/GLAD_Instructions.pdf) document.

