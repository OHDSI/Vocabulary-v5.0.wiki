# **ICD10CN**

ICD10CN is a local Chinese edition of [International classification of diseases 10](https://github.com/OHDSI/Vocabulary-v5.0/wiki/Vocab.-ICD10). It is notably different from other editions for including WHO classification for neoplasm morphologies (similar to [ICDO3](https://github.com/OHDSI/Vocabulary-v5.0/wiki/Vocab.-ICDO3) vocabulary).


#### **Concept names**

Since the official release of ICD10CN does not include English translations, most displayed concept names were automatically translated in bulk with review pending. Some concept names are taken from matching concepts belonging to other classifications (namely ICD10 and ICDO3).

All concepts retain their original Chinese names as synonyms.


#### **Domains and Standard status**

All ICD10CN concepts are non-standard and most are mapped to standard Condition concepts from other SNOMED-CT and ICDO3.

Concepts in ICD10CN belong to the same domain as their mapping targets. Concepts without mapping are considered Observation.


#### **Concept Classes**

All concepts in ICD10CN belong to one of five classes:

**1. ICD10 Hierarchy, ICD10 Chapter, ICD10 SubChapter** These concepts represent hierarchical levels of ICD10CN.

**2. ICD10 code** These concepts represent usual billable codes for diagnoses.

**3. ICD10 Histology** These concepts represent histology of neoplastic diseases. These numeric codes consist of 6 characters.



* First 4 digits represent morphology. Combinations meaning is shared with those in ICDO3 vocabulary.
* 5th digit represents subtype of histologic diagnosis.
* 6th digit separated by slash represents behaviour of the neoplasm.


#### **Relationship and hierarchy**

Even though internal hierarchy is imported as is from sources, ICD10CN concepts do not form hierarchical relationships in OMOP CDM, because they are not considered Standard.

Only external relations ICD10CN concepts have are 'Maps to' relations sourced from matching concepts in ICD10 and ICDO3 vocabularies.
