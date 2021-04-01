# HCPCS - Healthcare Common Procedure Coding System
The Healthcare Common Procedure Coding System (HCPCS, often pronounced by its acronym as "hick picks") is a set of health care codes based on the American Medical Association's Current Procedural Terminology (CPT). [Wikipedia](https://en.wikipedia.org/wiki/Healthcare_Common_Procedure_Coding_System)
It is a collection of codes that represent procedures, supplies, products and services which may be provided to Medicare beneficiaries and to individuals enrolled in private health insurance programs.

## Sources
To build the HCPCS vocabulary two sources are consumed: the [UMLS master files](http://www.nlm.nih.gov/research/umls/licensedcontent/umlsknowledgesources.html) and the [Medicare coding](https://www.cms.gov/Medicare/Coding/HCPCSReleaseCodeSets/Alpha-Numeric-HCPCS) data.

### Transformation
The procedures for transforming Concepts from the source to the OMOP Standard Vocabularies can be found [on the OHDSI GitHub](https://github.com/OHDSI/Vocabulary-v5.0/tree/master/HCPCS).

### Concept Names
All Concepts are assigned the longest of all available names.

### Concept Code
The alphanumeric HCPCS code is used for the concept code, built from a character in position 1 followed by 4 digits in position 2 to 5.

### Standard Concepts
About a third of the codes are non-Standard which means that they are mapped to the respective Standard concepts defined by the vocabulary team. Technically, they have single (1-to-1) or several (1-to-many) "Maps to" relationships in the concept_relationship_table. Because of the frequently quite specific description, in many cases no matching standard concept can be found and therefore the respective HCPCS code becomes Standard.

## Domains
For each Concept, the Domain is inferred from the SNOMED Concept it is mapped to. If a Source Concept is mapped to more than one target SNOMED Concept, a combination Domain is assigned. If a Concept has no mappings the Domain is inferred from its neighboring codes.

| Domain | Notes | 
| ----- | ----- |  
| Condition | |
| Device | |
| Drug | |
| Measurement | |
| Observation | |
| Procedure | |

## Concept Classes
HCPCS has two relevant Concept Classes: "HCPCS" and "HCPCS Modifier". "HCPCS" build the majority of the codes and represent the regular concepts as described before. "HCPCS Modifier" Concepts explain a certain main concept by adding a certain attribute such as "Administered intravenously" or "Administered subcutaneously". They do not follow the above described format for codes as they have an alphanumeric two character code. A third class is "HCPCS class", a classification system, for which the concepts have now been deprecated. It has a three character code format.

| Class | Notes | 
| ----- | ----- |  
| HCPCS | |
| HCPCS Modifier | |
| HCPCS Class | |

## Concept Relationships
There are only mapping relationships defined for HCPCS.

### HCPCS mappings

About one third of the HCPCS concepts are non-Standard Concepts and therefore are mapped to Standard Concepts through records in the CONCEPT_RELATIONSHIP table. Depending on the domain, mappings point to RxNorm, LOINC or SNOMED-based concepts. Most of these concepts are in the Drug, Device, Procedure, Measurement and Observation Domain. All mappings are manually maintained by a team of curators.

Most mappings establish one-to-one equivalence between the Concepts. However, some HCPCS Concepts are pre-coordinated (consist of several semantic components), contain negations, declarations about conditions at an unspecified time in the past (e.g. medical history of), declarations about people other than the patient (e.g. family history), lab test findings, mixed mother/child conditions or Observations. All these cases are properly handled as described in the [Mapping description](https://www.ohdsi.org/web/wiki/doku.php?id=documentation:vocabulary:mapping). 

### Hierarchy
HCPCS standard concepts do participate in the hierarchy of the CONCEPT_ANCESTOR table when there is a relation to hierarchical concepts.

## Instructions for ETL
All non-Standard HCPCS concepts have to be mapped to the corresponding Standard Concepts using the CONCEPT_RELATIONSHIP table ("Maps to" and occasionally "Maps to value" records). 