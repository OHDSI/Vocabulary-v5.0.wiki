<h2><strong>ICD Family Vocabularies</strong></h2>


<p>
ICD10 is a coding system developed by the WHO for disease and mortality reporting.
</p>
<p>
In some countries, ICD10 is extended by local codes. For example, in the US a derivative system called ICD10CM is in use, in Germany a similar ICD10GM. Even though many of the codes are shared, those country-specific coding systems are separate and distinct vocabularies in their own right in the OMOP Standardized Vocabularies.
</p>
<h2><strong>ICD10</strong></h2>


<h3><strong>Sources</strong></h3>


<ul>

<li><a href="https://icd.who.int/browse10/2019/en">WHO ICD10 Guideline</a>

<li><a href="https://apps.who.int/classifications/apps/icd/ClassificationDownloadNR/login.aspx?ReturnUrl=%2fclassifications%2fapps%2ficd%2fClassificationDownload%2fDLArea%2fDownload.aspx">Classifications Download Area</a>
</li>
</ul>
<h3><strong>Transformation</strong></h3>


<p>
The procedures for transforming concepts from the source to the OMOP Standard Vocabularies can be found <a href="https://github.com/OHDSI/Vocabulary-v5.0/tree/master/ICD10">on the OHDSI GitHub</a> in the respective folders.
</p>
<h3><strong>Concept Names</strong></h3>


<p>
All Concepts are assigned the longest of all available names.
</p>
<h3><strong>Concept Code</strong></h3>


<p>
All ICD10 codes are represented in the format containing the dot.
</p>
<h3><strong>Standard Concepts</strong></h3>


<p>
All ICD10 codes are non-Standard which means that they are mapped to the respective Standard concepts defined by the vocabulary team. Technically, they have single (1-to-1) or several (1-to-many) “Maps to” relationships in the concept_relationship_table. Due to the peculiarities of ICD vocabularies names where ‘AND’ actually means ‘OR’, most mappings are <a href="https://github.com/OHDSI/Vocabulary-v5.0/wiki/Pre--and-Post-coordination-Modeling">pre-coordinated</a>.
</p>
<h3><strong>Concept Classes</strong></h3>


<p>
ICD10 has two Concept Classes: “ICD10 code” and “ICD10 Hierarchy”. “ICD10 Hierarchy” Concepts are all highest level 3-character codes. All codes that are subclassifications of them and contain a dot in the code are Concept Class “ICD10 code”.
</p>
<h3><strong>Domains</strong></h3>


<p>
Currently, for each ICD10 concept, the domain is inferred from the concept it is mapped to. 
</p>
<p>
The ‘Condition’ domain is assigned to all the codes for malignant tumors (those starting from ‘C’).
</p>

<table>
  <tr>
   <td><strong>Domain</strong>
   </td>
   <td><strong>Notes</strong>
   </td>
  </tr>
  <tr>
   <td>Condition
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Measurement
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Observation
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Procedure
   </td>
   <td>
   </td>
  </tr>
</table>


<h3><strong>Concept Relationships</strong></h3>


<p>
There are mapping relationships defined for ICD10. There are also internal hierarchical ‘Is a’ and reverse ‘Subsumes’ relationships between ICD10 chapters, subchapters, and codes. 
</p>
<h4><strong>Mapping sources:</strong></h4>


<p>
Most mappings were curated manually. Mapping candidates have been collected from SNOMED to ICD10, SNOMED to ICD10CM equivalence tables, and through UMLS and NCIm. Mapping consistency and reuse within the ICD Family is carried out through Сommon Data Environment (<a href="https://github.com/OHDSI/Vocabulary-v5.0/wiki/Common-Data-Environment-(CDE)-for-OMOP-Vocabularies-mapping,-harmonization-and-reuse">CDE</a>).
</p>
<h4><strong>ICD10 to Standard map </strong></h4>


<p>
ICD10 concepts are non-Standard concepts and therefore are mapped to standard concepts through records in the CONCEPT_RELATIONSHIP table. Most of the target standard concepts are in the Condition domain, but despite the fact that ICD10 is a “Classification of Disease” some of them get mapped to Procedure, Measurement, and Observation domain concepts. 
</p>
<p>
Most mappings establish one-to-one equivalence between the concepts. However, some ICD10 Concepts are pre-coordinated (consist of several semantic components), contain negations, declarations about conditions at an unspecified time in the past (e.g. medical history of), declarations about people other than the patient (e.g. family history), lab test findings, mixed mother/child Conditions or Observations. 
</p>

<table>
  <tr>
   <td><strong>Target concept Domain</strong>
   </td>
   <td><strong>Number of ICD codes</strong>
   </td>
  </tr>
  <tr>
   <td>Condition
   </td>
   <td>15816
   </td>
  </tr>
  <tr>
   <td>Observation
   </td>
   <td>3008
   </td>
  </tr>
  <tr>
   <td>Procedure
   </td>
   <td>272
   </td>
  </tr>
  <tr>
   <td>Measurement
   </td>
   <td>160
   </td>
  </tr>
  <tr>
   <td>Device
   </td>
   <td>78
   </td>
  </tr>
  <tr>
   <td>Meas Value
   </td>
   <td>62
   </td>
  </tr>
</table>


<h4><strong>Instructions for ETL</strong></h4>


<p>
All ICD10 concepts are non-Standard. That means they have to be mapped to the corresponding Standard concepts using the CONCEPT_RELATIONSHIP table (“Maps to” and “Maps to value” records). Most of them are mapped to single Condition concepts, generating one-to-one records in the CONDITION_OCCURRENCE table, but some of them create multiple records or mappings to other domains.
</p>
<h3><strong>Hierarchy </strong></h3>


<p>
All ICD Family vocabularies have a simple hierarchy, where every concept has only one parent concept. ICD10 Concepts are non-Standard Concepts and therefore do not participate in the hierarchy of the CONCEPT_ANCESTOR table.
</p>
<h2><strong>ICD10CM</strong></h2>


<p>
ICD10CM is a coding system used in the USA. It was developed by a component of the US Department of Health and Human Services as an adaptation of the WHO ICD10 coding system, and contains a large number of additions and extensions:
</p>
<ul>

<li>Laterality of conditions

<li>Initial encounter, subsequent encounter with the healthcare system

<li>Routine healing and delayed healing information

<li>More detail for injuries and external causes of injuries
</li>
</ul>
<p>
ICD10CM is often simply referred to as ‘ICD-10’ in the literature, creating confusion with the WHO ICD10. Many of the codes are equivalent, but because of the modifications and additions, it is a vocabulary in its own right in the OMOP Standardized Vocabularies.
</p>
<h3><strong>Transformation</strong></h3>


<p>
The procedures for transforming Concepts from the source to the OMOP Standard Vocabularies can be found <a href="https://github.com/OHDSI/Vocabulary-v5.0/tree/master/ICD10CM">here</a>.
</p>
<h3><strong>Concept Names</strong></h3>


<p>
All Concepts are assigned the longest of all available names.
</p>
<h3><strong>Concept Code</strong></h3>


<p>
All ICD10CM codes are represented in the format containing the dot.
</p>
<h3><strong>Standard Concepts</strong></h3>


<p>
All ICD10CM codes are non-Standard.
</p>
<h3><strong>Concept Classes</strong></h3>



<table>
  <tr>
   <td><strong>Concept Class</strong>
   </td>
   <td><strong>Notes</strong>
   </td>
  </tr>
  <tr>
   <td>3-char nonbill code
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>3-char billing code
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>4-char nonbill code
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>4-char billing code
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>5-char nonbill code
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>5-char billing code
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>6-char nonbill code
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>6-char billing code
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>7-char billing code
   </td>
   <td>There are no 7-character non-billing codes
   </td>
  </tr>
</table>


<p>
ICD10CM Concept Classes identify each Concept as part of the general coding scheme of diagnoses and disorders, classified into 21 Chapters (not explicitly identified in the OMOP Standardized Vocabularies). In addition, the Concept Classes distinguish between billing and non-billing codes. These are defined according to the Health Care Services Coding System of the Centers of Medicare and Medicaid Services (CMS). Billing codes are designated for reimbursement of services, while higher-level codes are non-billing.
</p>
<p>
<strong>Domains</strong>
</p>
<p>
For each ICD10CM Concept, the Domain is inferred from the Target Concept it is mapped to. If an ICD10CM Source Concept is mapped to more than one target SNOMED Concept, a combination Domain is assigned. The ‘Condition’ domain is assigned to all the codes for malignant tumors (those starting from ‘C’).
</p>

<table>
  <tr>
   <td><strong>Domain</strong>
   </td>
   <td><strong>Notes</strong>
   </td>
  </tr>
  <tr>
   <td>Condition
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Condition/Device
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Condition/Meas
   </td>
   <td>Only deprecated legacy codes
   </td>
  </tr>
  <tr>
   <td>Measurement
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Observation
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Procedure
   </td>
   <td>
   </td>
  </tr>
</table>


<h3><strong>Concept Relationships</strong></h3>


<p>
For mapping sources, mapping algorithms, and instructions for ETL see ICD10.
</p>

<table>
  <tr>
   <td><strong>Target concept Domain</strong>
   </td>
   <td><strong>Number of ICD codes</strong>
   </td>
  </tr>
  <tr>
   <td>Condition
   </td>
   <td>111636
   </td>
  </tr>
  <tr>
   <td>Observation
   </td>
   <td>17851
   </td>
  </tr>
  <tr>
   <td>Procedure
   </td>
   <td>611
   </td>
  </tr>
  <tr>
   <td>Measurement
   </td>
   <td>433
   </td>
  </tr>
  <tr>
   <td>Meas Value
   </td>
   <td>131
   </td>
  </tr>
  <tr>
   <td>Device
   </td>
   <td>79
   </td>
  </tr>
  <tr>
   <td>Drug
   </td>
   <td>9
   </td>
  </tr>
</table>


<h2><strong>ICD10GM, ICD10CN, CIM10, KCD7</strong></h2>


<p>
ICD10GM source: International Classification of Diseases, Tenth Revision, <a href="https://www.dimdi.de/dynamic/.downloads/klassifikationen/icd-10-gm">German Edition</a>
</p>
<p>
ICD10CN source: International Classification of Diseases, Tenth Revision, Chinese Edition (<a href="https://www.sac.gov.cn/">CAMS</a>)
</p>
<p>
CIM10 source: International Classification of Diseases, Tenth Revision, French Edition (<a href="https://www.atih.sante.fr/nomenclatures-de-recueil-de-linformation/cim">ATIH</a>)
</p>
<p>
KCD7 source: Korean Standard Classification of Diseases and Causes of Death, 7th Revision (<a href="https://www.hira.or.kr/main.do">STATISTICS KOREA</a>)
</p>
<h3><strong>Transformation</strong></h3>


<p>
The procedures for transforming Concepts from the source to the OMOP Standard Vocabularies can be found on the OHDSI GitHub.
</p>
<h3><strong>Concept Names</strong></h3>


<p>
Concept names are reused from ICD10 by code where possible. All other names are acquired through translation from the original language to English. 
</p>
<h3><strong>Concept Code</strong></h3>


<p>
All codes are represented in the format containing the dot.
</p>
<h3><strong>Standard Concepts</strong></h3>


<p>
All codes are non-Standard.
</p>
<h3><strong>Concept Classes</strong></h3>


<p>
Concept_class for ICD10GM, CIM10, and ICD10CN concepts is adopted from ICD10.
</p>
<p>
All KCD7 concepts have concept_class ‘KCD7 code’.
</p>
<p>
<strong>Domains</strong>
</p>
<p>
For each Concept, the Domain is inferred from the Target Concept it is mapped to. 
</p>
<p>
<strong>Concept Relationships</strong>
</p>
<p>
In most cases, mappings are reused from ICD10. In the case of manual mappings consistency is supported through the CDE.
</p>
