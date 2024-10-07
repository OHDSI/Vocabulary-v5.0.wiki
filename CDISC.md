<h1><strong>CDISC</strong></h1>


<h2><strong>Overview</strong></h2>


<p>
The <a href="https://www.cdisc.org/">Clinical Data Interchange Standards Consortium</a> (CDISC) is an open, non-profit organization that develops and supports global data standards to improve the quality and interoperability of data in medical research and healthcare. CDISC partners with NCI Enterprise Vocabulary Services (EVS) to develop and support controlled terminology for all CDISC standards initiatives. 
</p>
<p>
Currently, only the CDISC Controlled Terminology supporting Study Data Tabulation Model (SDTM) is represented as OMOP vocabulary. NCI maintains it as part of the NCI-metathesaurus.
</p>
<h3><strong>Sources</strong></h3>


<p>
All the CDISC sources were obtained from <a href="https://ncim.nci.nih.gov/ncimbrowser/">NCI-metathesaurus</a>.
</p>
<p>
Information about concepts can be found in the <strong>mrconso</strong> table.
</p>
<p>
<strong>Table 1 – Fields from NCIm mrconso table used for CDISC integration as OMOP vocabulary</strong>
</p>

<table>
  <tr>
   <td><strong>mrconso field name</strong>
   </td>
   <td><strong>mrconso field definition</strong>
   </td>
   <td><strong>The way it was used during the CDISC OMOP conversion</strong>
   </td>
  </tr>
  <tr>
   <td>cui
   </td>
   <td>Unique concept identifier
   </td>
   <td>Used during mappings integration.
<p>
Can potentially be used to obtain concept hierarchy
   </td>
  </tr>
  <tr>
   <td>scui
   </td>
   <td>The source asserted concept identifier
   </td>
   <td>Represented as concept_code
   </td>
  </tr>
  <tr>
   <td>code
   </td>
   <td>Most useful source asserted identifier (if the source vocabulary has more than one identifier), or a Metathesaurus-generated source entry identifier (if the source vocabulary has none)
   </td>
   <td>Used to identify the second part of the concept_code, which is represented in the ‘str’ field
   </td>
  </tr>
  <tr>
   <td>str
   </td>
   <td>All set of concept names within one scui
   </td>
   <td>Used to obtain concept_names, second parts of concept_codes, synonyms
   </td>
  </tr>
</table>


<h3><strong>Transformation</strong></h3>


<p>
The procedures for transforming Concepts from the source to the OMOP Standard Vocabularies can be found <a href="https://github.com/OHDSI/Vocabulary-v5.0/tree/master/CDISC">on the OHDSI GitHub</a>. 
</p>
<h3><strong>Concept Names</strong></h3>


<p>
Single concept’s characteristics (concept_code, concept_name, concept_synonym) are represented within one scui in the mrconso table. According to the prioritization rules, concept_name was chosen from those defined in the ‘str’ field.  All other ‘str’ values within the same scui having sab = ‘CDISC’, were taken as synonyms.
</p>
<p>
Rules to define a concept_name:
</p> 
<ol>
 
<li>When code like ‘%CD’ exists  – take ‘str’ with code without ‘%CD’ as a name (Table 2)
 
<li>When no code like ‘%CD’ is present – take ‘str’ where ‘mrconso.tty’ =’ PT’ and ‘mrconso.sab’ = ‘CDISC’ (not NCI) as a concept_name (Table 3)
 
<li>When no ‘PT’ with sab = ‘CDISC’ exists – take ‘str’ with tty = ‘SY’ and ispref = ‘Y’ (Table 4)
</li> 
</ol>
<h3><strong>Concept Code</strong></h3>


<p>
In most cases ‘scui’ was taken as concept_code. In some cases (where code like ‘%CD’ ‘code’ like ‘%CD’ exists) concept_code is complex and is represented as ‘scui’ concatenated with code as ‘code’ LIKE ‘%CD’ is considered to be the real source code, however, not all the concepts have it. 
</p>
<p>
See examples below.
</p>
<p>
<strong>Table 2 – code like ‘%CD’ exists </strong>
</p>

<table>
  <tr>
   <td colspan="5" ><strong>mrconso fields</strong>
   </td>
   <td rowspan="2" ><strong>CDISC OMOP attribute</strong>
   </td>
  </tr>
  <tr>
   <td><strong>scui</strong>
   </td>
   <td><strong>tty</strong>
   </td>
   <td><strong>sab</strong>
   </td>
   <td><strong>code</strong>
   </td>
   <td><strong>str</strong>
   </td>
  </tr>
  <tr>
   <td>C198232
   </td>
   <td>SY
   </td>
   <td>CDISC
   </td>
   <td>C198232
   </td>
   <td>Air Pressure
   </td>
   <td>concept_synonym
   </td>
  </tr>
  <tr>
   <td>C198232
   </td>
   <td>PT
   </td>
   <td>NCI
   </td>
   <td>C198232
   </td>
   <td>Air Pressure
   </td>
   <td>-
   </td>
  </tr>
  <tr>
   <td>C198232
   </td>
   <td>PT
   </td>
   <td>CDISC
   </td>
   <td>SDTM-AUTEST
   </td>
   <td>Air Pressure
   </td>
   <td>concept_name
   </td>
  </tr>
  <tr>
   <td>C198232
   </td>
   <td>PT
   </td>
   <td>CDISC
   </td>
   <td>SDTM-AUTEST<strong>CD</strong>
   </td>
   <td>AIRPRSSR
   </td>
   <td>2nd part of the concept_code
   </td>
  </tr>
</table>


<p>
In the example above, <strong>AIRPRSSR</strong> was assigned as the second part of the  <strong>concept_code (C198232-AIRPRSSR)</strong>, and <strong>Air Pressure</strong> – as the <strong>concept_name</strong>. Other str, except that for NCI, are synonyms. 
</p>
<p>
<strong>Table 3 – code like ‘%CD’ does not exist</strong>
</p>

<table>
  <tr>
   <td colspan="5" ><strong>mrconso fields</strong>
   </td>
   <td rowspan="2" ><strong>CDISC OMOP attribute</strong>
   </td>
  </tr>
  <tr>
   <td><strong>scui</strong>
   </td>
   <td><strong>tty</strong>
   </td>
   <td><strong>sab</strong>
   </td>
   <td><strong>code</strong>
   </td>
   <td><strong>str</strong>
   </td>
  </tr>
  <tr>
   <td>C40407
   </td>
   <td>SY
   </td>
   <td>CDISC
   </td>
   <td>C40407
   </td>
   <td>Wilms Tumor of the Kidney
   </td>
   <td>concept_synonym
   </td>
  </tr>
  <tr>
   <td>C40407
   </td>
   <td>SY
   </td>
   <td>CDISC
   </td>
   <td>C40407
   </td>
   <td>Wilms' Tumor of the Kidney
   </td>
   <td>concept_synonym
   </td>
  </tr>
  <tr>
   <td>C40407
   </td>
   <td>SY
   </td>
   <td>CDISC
   </td>
   <td>C40407
   </td>
   <td>Embryonal Nephroma
   </td>
   <td>concept_name
   </td>
  </tr>
  <tr>
   <td>C40407
   </td>
   <td>SY
   </td>
   <td>CDISC
   </td>
   <td>C40407
   </td>
   <td>Nephroblastoma
   </td>
   <td>concept_synonym
   </td>
  </tr>
  <tr>
   <td>C40407
   </td>
   <td>SY
   </td>
   <td>CDISC
   </td>
   <td>C40407
   </td>
   <td>Renal Wilms' Tumor
   </td>
   <td>concept_synonym
   </td>
  </tr>
  <tr>
   <td>C40407
   </td>
   <td>PT
   </td>
   <td>CDISC
   </td>
   <td>C40407
   </td>
   <td>NEPHROBLASTOMA, MALIGNANT
   </td>
   <td>concept_name
   </td>
  </tr>
  <tr>
   <td>C40407
   </td>
   <td>PT
   </td>
   <td>NCI
   </td>
   <td>C40407
   </td>
   <td>Kidney Wilms Tumor
   </td>
   <td>concept_synonym
   </td>
  </tr>
</table>


<p>
In the example above, <strong>C40407</strong> was assigned as the  <strong>concept_code</strong>, and <strong>NEPHROBLASTOMA, MALIGNANT</strong> – as <strong>concept_name</strong>. Other str, except that for NCI, are synonyms. 
</p>
<p>
<strong>Table 4 – no ‘PT’ with sab = ‘CDISC’ exists </strong>
</p>

<table>
  <tr>
   <td colspan="6" ><strong>mrconso fields</strong>
   </td>
   <td rowspan="2" ><strong>CDISC OMOP attribute</strong>
   </td>
  </tr>
  <tr>
   <td><strong>scui</strong>
   </td>
   <td><strong>tty</strong>
   </td>
   <td><strong>ispref</strong>
   </td>
   <td><strong>sab</strong>
   </td>
   <td><strong>code</strong>
   </td>
   <td><strong>str</strong>
   </td>
  </tr>
  <tr>
   <td>C62017
   </td>
   <td>SY
   </td>
   <td>Y
   </td>
   <td>CDISC
   </td>
   <td>C62017
   </td>
   <td>Type 1 2nd degree AV Block
   </td>
   <td>concept_name
   </td>
  </tr>
  <tr>
   <td>C62017
   </td>
   <td>PT
   </td>
   <td>Y
   </td>
   <td>NCI
   </td>
   <td>C62017
   </td>
   <td>AV Block Second Degree Mobitz Type I
   </td>
   <td>-
   </td>
  </tr>
  <tr>
   <td>C62017
   </td>
   <td>PT
   </td>
   <td>Y
   </td>
   <td>NCI
   </td>
   <td>C62017
   </td>
   <td>Mobitz Type I Second Degree AV Block
   </td>
   <td>-
   </td>
  </tr>
  <tr>
   <td>C62017
   </td>
   <td>PT
   </td>
   <td>Y
   </td>
   <td>NCI
   </td>
   <td>C62017
   </td>
   <td>AV Block Second Degree Möbitz Type I
   </td>
   <td>-
   </td>
  </tr>
</table>


<p>
In the example above, C62017 was assigned as the  <strong>concept_code</strong>, and <strong>Type 1 2nd degree AV Block, </strong>– as <strong>concept_name</strong>. 
</p>
<h3><strong>Standard Concepts</strong></h3>


<p>
All the CDISC concepts are not standard.
</p>
<h3><strong>Domains and Concept Classes</strong></h3>


<p>
Concept_class and domain_id will be obtained through mapping of Attributes from NCI mrsty table to SNOMED concept_classes and domains. In cases when one concept has several (2 or more) attributes and as a result several classes and/or domains – default class and domain are assigned (concept_class_id = ‘Observable Entity’, domain_id = ‘Observation’).
</p>
<p>
Mappings of CDISC attributes to SNOMED concept classes and domains are available from <a href="https://docs.google.com/spreadsheets/d/1qdkPVc1d86y0uyz2xp91MVBGR0yy0d-ulCR2mZWldL0/edit?gid=1027035775#gid=1027035775">here</a>.
</p>
<p>

<img src="https://github.com/OHDSI/Vocabulary-v5.0/blob/CDISC_illustration/wiki_imgs/CDISC_flow.png" width="70%" alt="alt_text" title="image_tooltip">

</p>

<table>
  <tr>
   <td><strong>domain_id</strong>
   </td>
   <td><strong>count</strong>
   </td>
  </tr>
  <tr>
   <td>Observation
   </td>
   <td>16897
   </td>
  </tr>
  <tr>
   <td>Measurement
   </td>
   <td>8158
   </td>
  </tr>
  <tr>
   <td>Spec Anatomic Site
   </td>
   <td>1792
   </td>
  </tr>
  <tr>
   <td>Procedure
   </td>
   <td>620
   </td>
  </tr>
  <tr>
   <td>Unit
   </td>
   <td>571
   </td>
  </tr>
  <tr>
   <td>Condition
   </td>
   <td>455
   </td>
  </tr>
  <tr>
   <td>Geography
   </td>
   <td>276
   </td>
  </tr>
  <tr>
   <td>Device
   </td>
   <td>208
   </td>
  </tr>
  <tr>
   <td>Provider
   </td>
   <td>41
   </td>
  </tr>
</table>


<h2><strong>Concept Relationships</strong></h2>


<h3><strong>Lateral relationships</strong></h3>


<p>
The only type of relationship introduced at the time of vocabulary integration was mapping ones: ‘Maps to’ and ‘Maps to value’. The majority of such relationships are uncurated, source-derived mappings. However, there is a portion of pre-selected codes curated manually. 
</p>
<p>
More mapping information (i.e. provenance and directionality)  can be found in the <a href="https://github.com/OHDSI/Vocabulary-v5.0/wiki/Vocabulary-Metadata">concept_relationship_metadata table</a>. No other lateral (intra-vocabulary) relationships were introduced.
</p>
<h3><strong>Hierarchy</strong></h3>


<p>
CDISC Concepts are non-Standard Concepts and therefore do not participate in the hierarchy of the CONCEPT_ANCESTOR table. No other hierarchical (intra-vocabulary) relationships were introduced.
</p>
<h2><strong>Instructions for ETL</strong></h2>


<p>
All the CDISC concepts are non-Standard. That means they have to be mapped to the corresponding Standard Concepts using the CONCEPT_RELATIONSHIP table ("Maps to" and occasionally "Maps to value" records). Most of them are mapped to single Concepts, generating one-to-one records, but some of them create multiple records or have mappings to other domains.
</p>
<p>
From the ETL perspective it is necessary to  use sequential joins to obtain proper mappings:
</p>
<p>
For cases when you work with <strong>CDISC names </strong>fields in your data, the querying scenarios are 
</p>
<ul>

<li>JOIN to concept_name  or JOIN to concept_synonym<br>
</li>
</ul>
<p>
For cases when you work with <strong>CDISC codes </strong>fields in your data, the querying scenarios are: 
</p>
<ul>

<li>JOIN to the second part of the concept_code or JOIN to the first part of the concept_code or JOIN to concept_name or JOIN to concept_synonym
</li>
</ul>