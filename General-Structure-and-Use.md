The OMOP Standardized Vocabularies combine a number of different vocabularies that are used for different aspects of recording healthcare information. These different purposes cause the vocabularies to come with different formats, quality, comprehensiveness and coverage, and life cycle. In order to bring some order into this variability, a number of structural elements were introduced and exposed to the vocabularies, which are described in the following.

Note: Even though the content of the vocabularies are left intact, the OMOP CDM format force a different representation of each vocabulary when compared to its native form. If you need a vocabulary in its native form, **do not use the OMOP Standardized Vocabularies**. They are explicitly meant to be used for building an OMOP CDM and in some cases (such as for SNOMED) specific license restrictions limit its use within an OMOP CDM. 

`The Vocabularies should not be used for purposes of individual patient healthcare.`

## Availability, License, Download

Vocabularies that are Open Source can be freely browsed and downloaded from [Athena]( https://athena.ohdsi.org/). When you register a user for Athena, you have to acknowledge that you following the licenses of the individual vocabularies. A number of license restricted vocabularies that have been derived from commercially available content (such as MedDRA or drug dictionaries like GPI from Wolters Kluwer) can only be accessed after requesting access and providing proof that the requesting user does hold a license for the vocabulary in question . The license request process is manual, and the requester will receive an email requesting said proof after a short while.

## Domain and Vocabularies

The Standardized Vocabularies are organized into Domains and Vocabularies. Domains refer to the nature or type of a clinical entity. It also defines the CDM data table where a data record is to be stored. Vocabularies are sets of concepts imported from an external national or international existing standard, or de-novo created by the Vocabulary Team if no suitable standard is available.

**Note**: There is no one-to-one relationship between domains and vocabularies. Some vocabularies are very broad, such as SNOMED or Read, and contain concepts of all medical domains. Other vocabularies are specific for a certain domain, such as RxNorm for Drugs or ICD9Proc for Procedures. In many cases Vocabularies are generally assumed in the community to be of a single domain, when in fact they are not. For example, CPT4 and HCPCS are expected by their name to contain Procedure codes only, but in reality contain Observation, Condition, Device and Drug concepts. 

![Domains and Vocabs](https://github.com/OHDSI/Vocabulary-v5.0/blob/master/wiki_imgs/domainsandvocabs.jpg)

## Standard, Classification and Source Concepts

Within a domain, codes come from a number of vocabularies, and their codes have often identical or overlapping meanings. To bring order to this situation, each of them is assigned one of three designations:

**Standard Concept (standard_concept = 'S')**

Standard Concept are the “official” Concepts that are to be used to represent a unique clinical entity in the standardized clinical data tables of the OMOP CDM. Their concept ID is written to the respective *_concept_id field. Usually, Standard Concepts are sourced from well-established vocabularies that have a comprehensive coverage of the domain and the concepts are well-defined. For example in the Condition domain, this is achieved through the SNOMED vocabulary. If no comprehensive list of available entities is available in a certain domain, such as the Device domain, Standard Concepts come from a variety of different Vocabularies. Same is true for the Procedure and Visit domains.

**Classification Concepts (standard_concept = 'C')**

These have a hierarchical relationship to Standard Concepts and can therefore be used to query for Standard Concepts using the records of the CONCEPT_ANCESTOR table. However, they themselves cannot appear in the data tables. For example, the concept [4283987](https://athena.ohdsi.org/search-terms/terms/4283987) “ANTICOAGULANTS” of the Vocabulary “VA Class” cannot appear in the DRUG_EXPOSURE or DRUG_ERA tables, but its descendant concepts that have the Concept Class “Ingredient”, “Clinical Drug” or “Branded Drug” can.

Classification Concepts may be sourced from different Vocabularies than the Standard Concepts. Note that Classification Concepts are not unique. For example, there are Concepts for the Drug Class “Anticoagulants” coming from the NDF-RT, VA Class, ETC and ATC Vocabularies. Also note that the membership depends on the Vocabulary. In most cases the membership list of equivalent Classification Concepts are similar or identical, but the medical science does not provide a generally agreed upon standard definition of these classes.

**Source Concepts (standard_concept = NULL)**

These are all remaining Concepts that are not Standard or Classification Concepts. Note that Concepts can change their designation over time: if they are deprecated (valid_end_date is less than 2099-12-31 and invalid_reason = 'D' or 'U'), formerly Standard or Classification Concepts will turn into Source Concepts.

Source Concepts can only appear in the *_source_concept_id fields of the data tables. They represent the code in the source data. Each Source Concept is mapped to one or more Standard Concepts during the ETL process. If no mapping is available, the Standard Concept with the concept_id = 0 is written into the *_concept_id field. See the OMOP CDM [Conventions](https://ohdsi.github.io/CommonDataModel/dataModelConventions.html) for details.

For all Concepts in a domain, this creates the following logical structure: 

![Concept Structure](https://github.com/OHDSI/Vocabulary-v5.0/blob/master/wiki_imgs/concept_structure.jpg)

Source Concepts are mapped through a mapping to Standard Concepts and these have relationships of various semantic natures to each other. In addition, they have hierarchical relationships to each other and the Classification Concepts, in this case derived from the vocabularies A, B and C. Hierarchical relationships amongst Classification Concepts generally are only happening between Concepts of the same vocabulary.

All concepts are stored in the CONCEPT table. Find more details about the vocabulary tables in the [CDM documentation](https://ohdsi.github.io/CommonDataModel/index.html).

The designation of a concept as Standard, Classification or Source depends on the particular concepts in a vocabulary. See the [specifications](https://github.com/OHDSI/Vocabulary-v5.0/wiki/Standardized-Vocabularies) for more details on each vocabulary.

## Relationships

We map the non-standard source concepts to standard ones (relationship_id "Maps to"). Source concepts without clear semantic content or outside the realm of observational research are not mapped. We adopt mappings from external sources or create them de novo. For successful standardization we aim at comprehensive coverage of all source concepts, which is a substantial task of importing, reviewing, modifying, and validating the maps.

We connect standard and classification concepts through polyhierarchies, defined as hierarchical trees allowing for more than one parent per concept. Non-standard concepts **are not included** in hierarchies, even though they may have a hierarchy in their source vocabulary. For example, ICD-10 concepts being all non-standard come with a simple hierarchy, which is not included in our polyhierarchy. On the other hand, standard SNOMED-CT concepts already have an internal hierarchy, to which we append ICD-O-3 concepts, forming a common hierarchical structure for the Condition domain. Like with mapping relationships, we aim at building a comprehensive hierarchical structure, which requires substantial generation, review and validation of hierarchical relationships.

Non-hierarchical (often called “part-of”) relationships are not curated by OHDSI, but may be imported if available from the source vocabulary for convenience. We make no attempt to create a comprehensive semantic knowledgebase of non- mapping or hierarchical relationships between concepts. All relationships are stored in the CONCEPT_RELATIONSHIP and all generation-spanning hierarchical relationships in the CONCEPT_ANCESTOR table, which we build based on the content of CONCEPT_RELATIONSHIP table.

