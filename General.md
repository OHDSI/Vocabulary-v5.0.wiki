# General Structure and Use

The OMOP Standardized Vocabularies combine a number of different vocabularies that are used for different aspects of recording healthcare information. These different purposes cause the vocabularies to come with different formats, quality, comprehensiveness and coverage, and life cycle. In order to bring some order into this variability, a number of structural elements were introduced and exposed to the vocabularies, which are described in the following.

Note: Even though the content of the vocabularies are left intact, the new format and structural elements will result in a different representation of each vocabulary when compared to its native form. If you need a vocabulary in its native form, **do not use the OMOP Standardized Vocabularies**. They are explicitly meant to be used for building an OMOP CDM and in many cases (such as for SNOMED) their use is restricted for use in an OMOP CDM. 

`In no case, the vocabularies can be used for clinical purposes.`

## Availability, License, Download

Vocabularies that are open source can be freely browsed and downloaded from [Athena]( https://athena.ohdsi.org/). When you register a user for Athena, you have to acknowledge that you are rightfully accessing SNOMED content which still has restrictions for non member countries. A number of license restricted vocabularies that have been derived from commercially available content (such as MedDRA or drug dictionaries like GPI from Wolters Kluwer) can only be accessed after requesting access AND providing proof that the requesting user does already hold a license for the terminology in question (which would make sense if the user's organization has codes from this terminology in their source data as they have been using it). The license request process is manually and the requester will receive an email requesting said proof after a short while.

## Domain and Vocabularies

The Standardized Vocabularies are organized into Domains and Vocabularies. Domains refer to the nature or type of a clinical entity. It also defines the CDM data table where a data record is to be stored. Vocabularies are sets of Concepts imported from an external national or international existing standard, or created by the Standardized Vocabularies Team if no suitable standard is available.

**Note**: There is no one-to-one relationship between Domains and Vocabularies. Some Vocabularies are very broad, such as SNOMED or Read, and contain Concepts of all medical Domains. Other vocabularies are specific for a certain Domain, such as RxNorm for Drugs or ICD9Proc for Procedures. In many cases Vocabularies are generally assumed in the community to be of a single Domain, when in fact they are not. For example, CPT4 and HCPCS are expected by their name to contain Procedure codes only, but in reality contain Observation, Condition, Device and Drug Concepts. 

![Domains and Vocabs](https://github.com/OHDSI/Vocabulary-v5.0/blob/master/wiki_imgs/domainsandvocabs.jpg)

## Standard, Classification and Source Concepts

Within a Domain, codes come from a number of Vocabularies, and their codes have often identical or overlapping meanings. To bring order to this situation, each of them is assigned one of three designations:
Standard Concept (standard_concept = 'S')

Standard Concept are the “official” Concepts that are to be used to represent a unique clinical entity in the Standardized Clinical Data Tables. Their Concept ID is written to the respective *_concept_id fields. Usually, Standard Concept are sourced from well-established Vocabularies that have a comprehensive coverage of the Domain and the Concepts are well-defined. For example, in the Condition Domain this is achieved through the SNOMED Vocabulary. If no comprehensive list of available entities is available in a certain Domain, such as the Device Domain, Standard Concepts come from a variety of different Vocabularies. Same is true for the Procedure Domain.
Classification Concepts (standard_concept = 'C')

These have a hierarchical relationship to Standard Concepts and can therefore be used to query for Standard Concepts using the records of the CONCEPT_ANCESTOR table. However, they themselves cannot appear in the Data Tables. For example, the MedDRA concept for “COPD” has hierarchical relationships to the Standard SNOMED-CT Concepts that are all forms of this disease. Likewise, the Concept [4283987](https://athena.ohdsi.org/search-terms/terms/4283987) “ANTICOAGULANTS” of the Vocabulary “VA Class” cannot appear in the DRUG_EXPOSURE or DRUG_ERA tables, but its Descendant Concepts that have the Concept Class “Ingredient”, “Clinical Drug” or “Branded Drug” can.

Classification Concepts may be sourced from different Vocabularies than the Standard Concepts. Note that Classification Concepts are not unique. For example, there are Concepts for the Drug Class “Anticoagulants” coming from the NDF-RT, VA Class, ETC and ATC Vocabularies. Also note that the membership depends on the Vocabulary. In most cases the membership list of equivalent Classification Concepts are similar or identical, but the medical science does not provide a generally agreed upon standard definition of these classes.
Source Concepts (standard_concept = NULL)

These are all remaining Concepts that are not Standard or Classification Concepts. Note that Concepts can change their designation over time: if they are deprecated (valid_end_date is less than 2099-12-31 and invalid_reason = 'D' or 'U'), formerly Standard or Classification Concepts will turn into Source Concepts.

Source Concepts can only appear in the *_source_concept_id fields of the Data Tables. They represent the code in the source data. Each Source Concept is mapped to one or more Standard Concepts during the ETL process. If no mapping is available, the Standard Concept with the concept_id = 0 is written into the *_concept_id field. See Data ETL Section for details.

For all Concepts in a Domain, this creates the following logical structure: 

![Concept Structure](https://github.com/OHDSI/Vocabulary-v5.0/blob/master/wiki_imgs/concept_structure.jpg)

Source Concepts are mapped through a mapping (relationship_id "Maps To") to Standard Concepts and these have relationships of various semantic natures to each other. In addition, they have hierarchical relationships to each other and the Classification Concepts, in this case derived from the Vocabularies A, B and C. Hierarchical relationships amongst Classification Concepts generally are only happening between Concepts of the same Vocabulary.

All Concepts are stored in the CONCEPT table, all relationships in the CONCEPT_RELATIONSHIP table and all generation-spanning hierarchical relationships in the CONCEPT_ANCESTOR table. The latter are only defined between Standard and Classification Concepts. Source Concepts **do not participate** in this hierarchical tree structure. Find more details about the vocabulary tables in the [CDM documentation](https://ohdsi.github.io/CommonDataModel/index.html).

The designation of a Concept as Standard, Classification or Source depends on the particular concepts in a Vocabulary. See the [specifications](https://github.com/OHDSI/Vocabulary-v5.0/wiki/Standardized-Vocabularies) for more details on each Vocabulary.