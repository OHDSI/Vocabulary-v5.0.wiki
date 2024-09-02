# **ICDO3**

ICDO3 (International Classification of Diseases for Oncology, Third Edition), often spelled “ICD-O-3”, is an international double classification system for coding neoplastic diseases by specifying both their morphology and anatomical location. It is currently implemented as a standard vocabulary, with OMOP-generated mappings and hierarchical relations to concepts from SNOMED CT vocabulary and other relationships mimicking SNOMED CT's internal model.

It also features precoordinated set of combined concepts featuring both those that were validated by [SEER](https://seer.cancer.gov/icd-o-3/) and reported by vocabulary users from encounters in their source data.


#### **Concept Classes**

There are three concept classes in ICDO3 vocabulary.

**1. ICDO Topography** Concepts that represent various body sites.

ICDO Topography concepts generally correspond to codes of malignant neoplastic condition concepts in [ICD10](https://github.com/OHDSI/Vocabulary-v5.0/wiki/Vocab.-ICD10) vocabulary and use the same format 4 character alphanumeric codes.


<table>
  <tr>
   <td><strong>CONCEPT_CODE</strong>
   </td>
   <td><strong>VOCABULARY_ID</strong>
   </td>
   <td><strong>CONCEPT_NAME</strong>
   </td>
   <td><strong>CONCEPT_CLASS_ID</strong>
   </td>
  </tr>
  <tr>
   <td>C15.2
   </td>
   <td>ICDO3
   </td>
   <td>Abdominal esophagus
   </td>
   <td>ICDO Topography
   </td>
  </tr>
  <tr>
   <td>C15.2
   </td>
   <td>ICD10
   </td>
   <td>Malignant neoplasm: Abdominal part of oesophagus
   </td>
   <td>ICD10 code
   </td>
  </tr>
  <tr>
   <td>C15
   </td>
   <td>ICDO3
   </td>
   <td>Esophagus
   </td>
   <td>ICDO Topography
   </td>
  </tr>
</table>


Benign neoplasms, in-situ neoplasms or neoplasms of uncertain behavior will still use the same ICD10 codes for malignant neoplasm to represent topography. Conversion tables from ICD10 conditions to ICDO3 topography codes are [provided by SEER](https://seer.cancer.gov/tools/conversion/ICD03toICD9CM-ICD10-ICD10CM.xls).

All topography concepts are valid and are either standard or mapped to Standard SNOMED concepts from 'Spec Anatomic Site' Domain.

**2. ICDO Histology** Concepts that represent various morphologies of neoplastic diseases. Histology codes are built from 2 parts separated by slash. First part consists of 4 digits and encodes morphology. Last digits encode behavior of the neoplasm.

Some cancer registries may store behavior of the neoplasm in a separate field. In OMOP morphology and behavior are treated as a single combined entity.

Outdated or unconfirmed histology concepts are deprecated in OMOP standard vocabularies but have Concept replaced by links to active counterparts whenever possible. All valid Histology concepts are either mapped to Standard concepts in SNOMED or are Standard themselves.

**3. ICDO Condition** Concepts that are formed by combining Histology and Topography concepts together to represent actual diagnosis. Since the number of all possible combinations is enormous and no universal validation list exists, only a limited number of valid combinations is included.

Codes of ICDO conditions are formed by concatenating Histology and Topography codes over hyphens. Condition names are concatenated from names of their attributes without any modifications from names of topography and histology. Source data is not expected to have neither these combined codes nor terms: usually codes for Histology and Topography are provided in separate fields.

Some ICDO Condition concepts feature only Histology or only Topography, as seen from their names and codes. These codes are created for each existing histology and topography to accommodate for incomplete source data.


<table>
  <tr>
   <td><strong>CONCEPT_CODE</strong>
   </td>
   <td><strong>CONCEPT_NAME</strong>
   </td>
   <td><strong>NOTE</strong>
   </td>
  </tr>
  <tr>
   <td>8933/3-NULL
   </td>
   <td>Neoplasm defined only by histology: Adenosarcoma
   </td>
   <td>Condition misses topography definition
   </td>
  </tr>
  <tr>
   <td>NULL-C50.9
   </td>
   <td>Neoplasm defined only by topography: Breast, NOS
   </td>
   <td>Condition misses histology definition
   </td>
  </tr>
  <tr>
   <td>8560/3-C34.9
   </td>
   <td>Adenosquamous carcinoma of lung, NOS
   </td>
   <td>Fully defined condition
   </td>
  </tr>
</table>


_Note: If condition definition misses histology attribute, it is often beneficial to treat topography code as pure ICD10 code_

All ICDO conditions have equivalence mappings or hierarchical relations built to SNOMED concepts from SNOMED Clinical Finding sub-hierarchy. This way ICDO3 Condition concepts form seamless extension of SNOMED hierarchy.

Relations for conditions are built automatically, using manual relations of Topographies and Histologies to corresponding SNOMED concepts. All SNOMED conditions that have exact match on attribute set are taken as mapping targets and all concepts that have more generic attribute set are made ancestors. Existing mappings, list of combinations and logic for building the condition hierarchy can be found on projects [github](https://github.com/OHDSI/Vocabulary-v5.0/tree/master/ICDO3).

Conditions built from outdated or unconfirmed histologies may still be standard with hierarchy participation if no other mapping is available.


#### **Standard status and hierarchy**

Since all concepts in ICDO3 vocabulary map to or form hierarchical relations with concepts in SNOMED CT, ICDO3 in OMOP can be seen as seamless extension of SNOMED hierarchy. Condition concepts without equivalence mappings are kept standard and have hierarchical relations to SNOMED concepts.

Hierarchical levels of both topography and histology attributes are present and have hierarchical relationships to subsuming attributes. Hierarchical attributes are valid, non-standard and do not participate in combination forming.


#### **Relationship**

All ICDO3 concepts excluding hierarchical levels of attributes have either hierarchical or mapping relations to SNOMED concepts.

Additionally, ICDO Condition have specific relations to ICDO Histology and ICDO Topography they originate from. Standard ICDO Conditions inherit and mimic SNOMED-specific relations to attributes from their ancestors.


#### **Domains**

ICDO3 concepts belong either to Spec Anatomic Site, Condition or to Observation domain.

Domains of concepts in ICDO3 vocabulary mimic Domains of concepts from corresponding SNOMED hierarchy.


<table>
  <tr>
   <td><strong>ICDO concept_class_id</strong>
   </td>
   <td><strong>SNOMED concept_class_id</strong>
   </td>
   <td><strong>Shared domain_id</strong>
   </td>
  </tr>
  <tr>
   <td>ICDO Topography
   </td>
   <td>Body Structure
   </td>
   <td>Spec Anatomic Site
   </td>
  </tr>
  <tr>
   <td>ICDO Histology
   </td>
   <td>Morph Abnormality
   </td>
   <td>Observation
   </td>
  </tr>
  <tr>
   <td>ICDO Condition
   </td>
   <td>Clinical Finding
   </td>
   <td>Condition
   </td>
  </tr>
</table>



#### **External links**



* [International association of cancer registries](http://www.iacr.com.fr/index.php?option=com_content&view=category&id=100): Primary source for histology and topography concepts
* [NIH SEER](https://seer.cancer.gov/icd-o-3/): ICDO3 coding guidelines and validation list
* [SNOMED CT editorial guide](https://confluence.ihtsdotools.org/display/DOCEG/SNOMED+CT+Editorial+Guide): used to create attribute extensions and manage hierarchy
* [Conversion tables from ICD10 conditions to ICD-O topography](https://seer.cancer.gov/tools/conversion/ICD03toICD9CM-ICD10-ICD10CM.xls): Recommended for use for ETL