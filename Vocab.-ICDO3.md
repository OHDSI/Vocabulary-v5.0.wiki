<h1><strong>ICDO3</strong></h1>


<p>
ICDO3 (International Classification of Diseases for Oncology, Third Edition), often spelled “ICD-O-3”, is an international double classification system for coding neoplastic diseases by specifying both their morphology and anatomical location. It is currently implemented as a standard vocabulary, with OMOP-generated mappings and hierarchical relations to concepts from SNOMED CT vocabulary and other relationships mimicking SNOMED CT's internal model.
</p>
<p>
It also features precoordinated set of combined concepts featuring both those that were validated by <a href="https://seer.cancer.gov/icd-o-3/">SEER</a> and reported by vocabulary users from encounters in their source data.
</p>
<h4><strong>Concept Classes</strong></h4>


<p>
There are three concept classes in ICDO3 vocabulary.
</p>
<p>
<strong>1. ICDO Topography</strong> Concepts that represent various body sites.
</p>
<p>
ICDO Topography concepts generally correspond to codes of malignant neoplastic condition concepts in <a href="https://www.ohdsi.org/web/wiki/doku.php?id=documentation:vocabulary:icd10">ICD10</a> vocabulary and use the same format 4 character alphanumeric codes.
</p>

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


<p>
Benign neoplasms, in-situ neoplasms or neoplasms of uncertain behavior will still use same ICD10 codes for malignant neoplasm to represent topography. Conversion tables from ICD10 conditions to ICDO3 topography codes are <a href="https://seer.cancer.gov/tools/conversion/ICD03toICD9CM-ICD10-ICD10CM.xls">provided by SEER</a>.
</p>
<p>
All topography concepts are valid and are either standard or mapped to Standard SNOMED concepts from 'Spec Anatomic Site' Domain.
</p>
<p>
<strong>2. ICDO Histology</strong> Concepts that represent various morphologies of neoplastic diseases. Histology codes are built from 2 parts separated by slash. First part consists of 4 digits and encodes morphology. Last digits encodes behavior of the neoplasm.
</p>
<p>
Some cancer registries may store behavior of the neoplasm in a separate field. In OMOP morphology and behavior are treated as a single combined entity.
</p>
<p>
Outdated or unconfirmed histology concepts are deprecated in OMOP standard vocabularies but have Concept replaced by links to active counterparts whenever possible. All valid Histology concepts are either mapped to Standard concepts in SNOMED or are Standard themselves.
</p>
<p>
<strong>3. ICDO Condition</strong> Concepts that are formed by combining Histology and Topography concepts together to represent actual diagnosus. Since number of all possible combinations is enormous and no universal validation list exists, only limited number of valid combinations is included.
</p>
<p>
Codes of ICDO conditions are formed by concatenating Histology and Topography codes over hyphen. Condition names are concatenated from names of their attributes without any modifications from names of topography and histology. Source data is not expected to have neither these combined codes nor terms: usually codes for Histology and Topography are provided in separate fields.
</p>
<p>
Some ICDO Condition concepts feature only Histology or only Topography, as seen from their names and codes. These codes are created for each existing histology and topography to accommodate for incomplete source data.
</p>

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


<p>
<em>Note: If condition definition misses histology attribute, it is often beneficial to treat topography code as pure ICD10 code</em>
</p>
<p>
All ICDO conditions have equivalence mappings or hierarchical relations built to SNOMED concepts from SNOMED Clinical Finding sub-hierarchy. This way ICDO3 Condition concepts form seamless extension of SNOMED hierarchy.
</p>
<p>
Relations for conditions are built automatically, using manual relations of Topographies and Histologies to corresponding SNOMED concepts. All SNOMED condition that have exact match on attribute set are taken as mapping targets and all concepts that have more generic attribute set are made ancestors. Existing mappings, list of combinations and logic for building the condition hierarchy can be found on projects <a href="https://github.com/OHDSI/Vocabulary-v5.0/tree/master/ICDO3">github</a>.
</p>
<p>
Conditions built from outdated or unconfirmed histologies may still be standard with hierarchy participation if no other mapping is available.
</p>
<h4><strong>Standard status and hierarchy</strong></h4>


<p>
Since all concepts in ICDO3 vocabulary map to or form hierarchical relations with concepts in SNOMED CT, ICDO3 in OMOP can be seen as seamless extension of SNOMED hierarchy. Condition concepts without equivalence mappings are kept standard and have hierarchical relations to SNOMED concepts.
</p>
<p>
Hierarchical levels of both topography and histology attributes are present and have hierarchical relationships to subsuming attributes. Hierarchical attributes are valid, non-standard and do not participate in combination forming.
</p>
<h4><strong>Relationship</strong></h4>


<p>
All ICDO3 concepts excluding hierarchical levels of attributes have either hierarchical or mapping relations to SNOMED concepts.
</p>
<p>
Additionally, ICDO Condition have specific relations to ICDO Histology and ICDO Topography they originate from. Standard ICDO Conditions inherit and mimic SNOMED-specific relations to attributes from their ancestors.
</p>
<h4><strong>Domains</strong></h4>


<p>
ICDO3 concepts belong either to Spec Anatomic Site, Condition or to Observation domain.
</p>
<p>
Domains of concepts in ICDO3 vocabulary mimic Domains of concepts from corresponding SNOMED hierarchy.
</p>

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


<h4><strong>External links</strong></h4>


<ul>

<li><a href="http://www.iacr.com.fr/index.php?option=com_content&view=category&id=100">International association of cancer registries</a>: Primary source for histology and topography concepts

<li><a href="https://seer.cancer.gov/icd-o-3/">NIH SEER</a>: ICDO3 coding guidelines and validation list

<li><a href="https://confluence.ihtsdotools.org/display/DOCEG/SNOMED+CT+Editorial+Guide">SNOMED CT editorial guide</a>: used to create attribute extensions and manage hierarchy

<li><a href="https://seer.cancer.gov/tools/conversion/ICD03toICD9CM-ICD10-ICD10CM.xls">Conversion tables from ICD10 conditions to ICD-O topography</a>: Recommended for use for ETL
</li>
</ul>