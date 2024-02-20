<h1><strong>2024 February Release</strong></h1>


<h3><strong>SNOMED</strong></h3>
<p>SNOMED UK Drug Extension Module <a href="https://forums.ohdsi.org/t/announcing-the-retirement-of-snomed-ct-uk-drug-extension/20487">has been excluded</a> from SNOMED OMOP vocabularies. Concepts that belonged to this module have been deprecated and linked to their duplicates in dm+d vocabulary. Their concept codes and names have been replaced by placeholders to avoid misuse. UK Drug Extension concepts in the Route domain have been de-standardized and mapped to standard Routes that belong to other SNOMED Modules.
</p>
<p>
The concept class Clinical Finding has been split into two concept classes: Disorder and Clinical Finding, as assigned in the source by SNOMED. This decision will help us to assign domains more easily and more precisely.
</p>
<p>
<a href="https://forums.ohdsi.org/t/de-standardization-of-snomed-concepts/20451">Concepts</a> that belong to Attribute, Location (except countries), Social Context (except concepts that carry the semantics of relatives, religion, occupation), Physical Force, and Physical Object (except concepts in the Device domain) concept classes have been de-standardized. 
</p>
<p>Domain assignment has been improved to achieve better accuracy. For example, concepts ‘Positive’, ‘Negative’, and ‘Malignant’ were moved from Spec Disease Status to the Meas Value domain, and countries were moved to the Geography domain.
</p>
<p>Pre-coordinated concepts that represent the results of evaluation procedures have been split and mapped to Measurements and their value. Concepts that cannot be properly mapped remain standard concepts in the Measurement domain. Pre-coordinated concepts that represent allergies have been split and mapped to ‘Allergy to substance’ + causative agent in a post-coordinated way.
</p>
<p>Concepts that belong to Observable Entity and Procedure concept classes in most cases represented semantic duplicates in the Measurement domain. According to SNOMED official documentation, the deduplication of Measurements should be performed towards Observable Entities as these concepts are supposed to represent the result of the evaluation procedure. However, we noticed that currently, most measurements in the Observable Entity concept class belong to the UK Clinical Extension Module and their hierarchy is much less complete than the hierarchy of Procedures. In such cases, we have built ‘Maps to’ relationships in the opposite direction - from Observable Entities to Procedures. If Observable Entity concepts belong to the SNOMED CT Core Module they remain standard with the duplicative Procedure concepts mapped to them.
Deduplication in the Measurement domain included mapping concepts in the Observable Entity concept class to their duplicates in the Staging/Scales concept class.
</p>
<p>Secondary neoplasm concepts have been mapped to the Cancer Modifier.
</p>
<p>Concepts in the Race and Provider domains have been mapped to standard concepts in the respective domains.
</p>


<h3><strong>MedDRA</strong></h3>
<p>MedDRA remains a classification vocabulary and can be used in two directions: to map source MedDRA codes to OMOP standard codes and to use MedDRA codes as classification concepts for concept set construction. Our efforts in this release have been focused on mapping Preferred Terms (PT), which means that the mapping of LLT terms stays without major changes. More detailed information can be found <a href="https://forums.ohdsi.org/t/meddra-overhaul-discussion/20896">at the forum</a>.
</p>
<p>
Using MedDRA concepts as classification will be available for mapped PT and LLT concepts. In this case, ‘Maps to’ links are used for hierarchy construction. PT and LLT concepts without corresponding ‘Maps to’ links will become non-standard. 
</p>

<h3><strong>HCPCS</strong></h3>
<p>Concepts that previously were assigned the Visit and Provider domains according to their mapping have been moved to the Observation domain according to the Community’s request.</a>.
</p>
<p>
All HCPCS concepts in the Drug domain have become non-standard as HCPCS is not a standard vocabulary for Drugs. All HCPCS concepts in the Drug domain are supposed to be mapped to standard concepts in the Drug domain. If concepts cannot be mapped due to lack of specificity, they are assigned with Procedure domain, embedded into the hierarchy of Procedures, and remain standard. 
</p>

<h3><strong>LOINC</strong></h3>
<p>LOINC vocabulary has been updated with its 2.76 Sep 2023 version.
</p>
<p>
The LOINC-SNOMED hierarchy was significantly expanded. Specifically, we've leveraged the outcomes of LOINC-SNOMED collaboration, particularly the <a href="https://loincsnomed.org/">LOINC ontology</a>, to enhance and refine the hierarchical relationships between SNOMED and LOINC Measurements.
</p>



<h1><strong>2023 August Release</strong></h1>


<h3><strong>VANDF</strong></h3>


<p>
In this release, we are refreshing VANDF and VA Class vocabularies - Veterans Health Administration National Drug File, one of RxNorm source vocabularies. 
</p>
<p>
We are completely changing the logic of the domain assignment. Previously, all of the concepts within VANDF vocabulary were considered drugs, even though they did not qualify as drugs in OHDSI. Currently, we are using hierarchical relationships with VA Class vocabulary to assign domains correctly.
</p>
<h3><strong>LOINC</strong></h3>


<p>
LOINC vocabulary will be updated with its 2.74 Feb 2023 version.

More COVID-2019-related lab tests will be included in the hierarchy of <a href="https://athena.ohdsi.org/search-terms/terms/756055">Measurement of Severe acute respiratory syndrome coronavirus 2 (SARS-CoV-2)</a>.
</p>
<p>
We detected and will fix the problem of LOINC - SNOMED hierarchy during the upcoming release. Some LOINC concepts had multiple ancestors in SNOMED, which are ancestors and descendants of each other:<br>
</p>

<table>
  <tr>
   <td>
   </td>
   <td><strong>concept_code</strong>
   </td>
   <td><strong>concept_name</strong>
   </td>
   <td><strong>relationship_id</strong>
   </td>
   <td><strong>concept_code</strong>
   </td>
   <td><strong>concept_name</strong>
   </td>
  </tr>
  <tr>
   <td rowspan="3" ><strong>Before</strong>
   </td>
   <td>12849-6
   </td>
   <td>Protein [Mass/volume] in Peritoneal dialysis fluid --7th specimen
   </td>
   <td>Is a
   </td>
   <td>74040009
   </td>
   <td>Protein measurement
   </td>
  </tr>
  <tr>
   <td>12849-6
   </td>
   <td>Protein [Mass/volume] in Peritoneal dialysis fluid --7th specimen
   </td>
   <td>Is a
   </td>
   <td>166776003
   </td>
   <td>Serum/plasma protein test (descendant of Protein measurement)
   </td>
  </tr>
  <tr>
   <td>12849-6
   </td>
   <td>Protein [Mass/volume] in Peritoneal dialysis fluid --7th specimen
   </td>
   <td>Is a
   </td>
   <td>166809004
   </td>
   <td>Electrophoresis: paraprotein  (descendant of Protein measurement)
   </td>
  </tr>
  <tr>
   <td><strong>After</strong>
   </td>
   <td>12849-6
   </td>
   <td>Protein [Mass/volume] in Peritoneal dialysis fluid --7th specimen
   </td>
   <td>Is a
   </td>
   <td>74040009
   </td>
   <td>Protein measurement
   </td>
  </tr>
</table>


<h3><strong>CPT4</strong></h3>



In the course of the <a href="https://github.com/OHDSI/Vocabulary-v5.0/releases/tag/v20230116_1673879193.000000">v20230116_major</a> release, a bunch of CPT4 concepts that carry the semantics of visits were de-standardized and mapped to standard concepts in the Visit domain and changed their domain according to the mapping. These domain changes caused a lot of difficulties in the ETL processes because CPT4 codes are not routinely used for creating visit records.  

The Vocabulary team considered the Community’s opinion (as per discussions on the OHDSI Forums and CDM WG), and are rolling back the domain changes in the upcoming August release. Also, we are preserving the mapping of these codes to the standard concepts in the Visit domain as they still carry the semantics of visits.

Equivalence relationships between CPT4 and SNOMED ( 'CPT4 - SNOMED cat' and 'CPT4 - SNOMED eq') are created using the inter-vocabulary synonymous and  categorical relationships present in the UMLS source, respectively. In the scope of this release, 2163 such links are added. Upon adding a new target concept to the UMLS source we are deprecating the previous link of equivalence for the respective CPT4 concept.


<h1><strong>2023 May Release</strong></h1>


<h3><strong>NAACCR</strong></h3>


<p>
This release enriches the NAACCR vocabulary with mappings built and provided by the community contributors. Around 1.5k of codes from 'NAACCR Value' concept class are de-Standardized and mapped over to the Cancer Modifier vocabulary. Related NAACCR Variables with their standard concept and validity parameters remained intact.
</p>
<p>
Make sure that your ETL is ready to implement the changes:
</p>
<ul>

<li>Retrieve the mappings from non-standard NAACCR Values to Cancer Modifier Measurement concepts (relationship_id = ‘Maps to’).

<li>Populate the measurement_concept_id with concept_id from the standard Cancer Modifier counterparts.

<li>Do not populate the value_as_concept_id field (even though it may be stored as the value in the source data).
</li>
</ul>
<p>
Concept_id for event fields should be selected depending on the mapping of NAACCR Value solely.
</p>
<p>
 	Different ETL scenarios are described in following table:
</p>

<table>
  <tr>
   <td colspan="7" ><strong>Source data  (NAACCR Variable-Value)</strong>
   </td>
   <td colspan="2" ><strong>OMOP CDM target</strong>
   </td>
  </tr>
  <tr>
   <td rowspan="2" ><strong>Logical group</strong>
   </td>
   <td colspan="3" ><strong>NAACCR Variable</strong>
   </td>
   <td colspan="3" ><strong>NAACCR Value</strong>
   </td>
   <td rowspan="2" ><strong>concept code</strong>
   </td>
   <td rowspan="2" ><strong>concept  name</strong>
   </td>
  </tr>
  <tr>
   <td><strong>concept code</strong>
   </td>
   <td><strong>concept  name</strong>
   </td>
   <td><strong>std concept</strong>
   </td>
   <td><strong>concept code</strong>
   </td>
   <td><strong>concept  name</strong>
   </td>
   <td><strong>std concept</strong>
   </td>
  </tr>
  <tr>
   <td rowspan="2" >1
   </td>
   <td>2860
   </td>
   <td>CS Mets Eval
   </td>
   <td>S
   </td>
   <td colspan="3" ><em>For cases when value is not mapped or not populated</em>
   </td>
   <td>2860
   </td>
   <td>CS Mets Eval
   </td>
  </tr>
  <tr>
   <td>2860
   </td>
   <td>CS Mets Eval
   </td>
   <td>S
   </td>
   <td>larynx_supraglottic@2860@3
   </td>
   <td>Meets criteria for AJCC pathologic staging of distant metastasis:||Specimen from metastatic site microscopically positive WITHOUT pre-surgical systemic treatment or radiation |OR specimen from metastatic site microscopically positive, unknown if pre-surg
   </td>
   <td>NULL
   </td>
   <td>OMOP4998856
   </td>
   <td>Metastasis
   </td>
  </tr>
  <tr>
   <td rowspan="2" >2.1
   </td>
   <td>774
   </td>
   <td>EOD Regional Nodes
   </td>
   <td>S
   </td>
   <td colspan="3" ><em>For cases when value is not mapped or not populated</em>
   </td>
   <td>774
   </td>
   <td>EOD Regional Nodes
   </td>
  </tr>
  <tr>
   <td>774
   </td>
   <td>EOD Regional Nodes
   </td>
   <td>S
   </td>
   <td>melanoma_choroid_ciliary_body@774@999
   </td>
   <td>Unknown; regional lymph node(s) not stated|Regional lymph node(s) cannot be assessed|Not documented in patient record||Death Certificate Only
   </td>
   <td>NULL
   </td>
   <td>NA
   </td>
   <td>NA
   </td>
  </tr>
  <tr>
   <td rowspan="2" >2.2
   </td>
   <td>774
   </td>
   <td>EOD Regional Nodes
   </td>
   <td>S
   </td>
   <td colspan="3" ><em>For cases when value is not mapped or not populated</em>
   </td>
   <td>NA
   </td>
   <td>NA
   </td>
  </tr>
  <tr>
   <td>774
   </td>
   <td>EOD Regional Nodes
   </td>
   <td>S
   </td>
   <td>net_jejunum_ileum@774@400
   </td>
   <td>Large mesenteric masses (greater than 2 cm)|Lymph node metastasis greater than 2 cm
   </td>
   <td>NULL
   </td>
   <td>OMOP4998946
   </td>
   <td>Regional spread to lymph node
   </td>
  </tr>
  <tr>
   <td rowspan="2" >2.3
   </td>
   <td rowspan="2" >774
   </td>
   <td rowspan="2" >EOD Regional Nodes
   </td>
   <td rowspan="2" >S
   </td>
   <td colspan="3" ><em>For cases when value is not mapped or not populated</em>
   </td>
   <td>774
   </td>
   <td>EOD Regional Nodes
   </td>
  </tr>
  <tr>
   <td>liver@774@800
   </td>
   <td>Regional lymph node(s), NOS|Lymph node(s), NOS
   </td>
   <td>S
   </td>
   <td>liver@774@800
   </td>
   <td>Regional lymph node(s), NOS|Lymph node(s), NOS
   </td>
  </tr>
  <tr>
   <td rowspan="2" >3
   </td>
   <td rowspan="2" >merkel_cell_penis@2870
   </td>
   <td rowspan="2" >Size of Metastasis in Lymph Nodes
   </td>
   <td rowspan="2" >NULL
   </td>
   <td colspan="3" ><em>Irrespective of value</em>
   </td>
   <td>OMOP4998351
   </td>
   <td>Dimension of Lymph Node
   </td>
  </tr>
  <tr>
   <td>merkel_cell_penis@2870@990
   </td>
   <td>Metastasis or tumor nests in regional lymph nodes, size cannot be assessed
   </td>
   <td>NULL
   </td>
   <td>OMOP4998946
   </td>
   <td>Regional spread to lymph node
   </td>
  </tr>
</table>


<p>
*std - standard_concept
</p>
<h3><strong>Smoking hierarchy</strong></h3>


<p>
	Our team continues remapping of smoking-related concepts to the OMOP Extension vocabulary. During our <a href="https://github.com/OHDSI/Vocabulary-v5.0/releases/tag/v20230116_1673879193.000000">last major release</a>, we created a set of OMOP Extension concepts to accompany the ETL <a href="https://forums.ohdsi.org/t/2022-us-symposium-65-smoking-conventions/17500?u=zhuk">Smoking convention</a>. The progress can be tracked <a href="https://forums.ohdsi.org/t/2022-us-symposium-65-smoking-conventions/17500/12">here</a> on the OHDSI Forum.
</p>
<p>
During this release we will focus on remapping of SNOMED concepts: the smoking-related SNOMED terms will be mapped to new OMOP Extension concepts. These changes affect smoking-related concept sets and cohorts built on currently standard SNOMED concepts. The top concept of hierarchy is <a href="https://athena.ohdsi.org/search-terms/terms/903652">Findings of tobacco or its derivatives use or exposure</a>. Tobacco users are now defined according to the type of the product they use (Smokeless, Electronic, Cigarettes, Cigars, etc.), while cigarette smokers are also classified according to the severity of smoking (Trivial, Light, Moderate, Heavy, Very heavy). <a href="https://athena.ohdsi.org/search-terms/terms/903650">Cigarette pack-years smoked during life</a> concept is intended to capture the cumulative consumption of cigarettes.
</p>
<p>
Note 1: these changes do not concern the concepts that are adjacent to smoking (for example, Nicotine dependence). Identification of patients who smoke can be based on more broad terms (such as nicotine dependence or nicotine abuse), more granular terms (such as fact of smoking, number of pack-years, etc.) or combination of such. The hierarchy we created enables clean representation and retrieval of the granular concepts. Your concept set design should depend on code utilization in the data intended to be used and intended specificity/sensitivity of your phenotype.
<p>
Note 2: in some cases post-coordination in <a href="https://github.com/OHDSI/Vocabulary-v5.0/wiki/Pre--and-Post-coordination-Modeling">data modeling</a> may be changed to pre-coordination and vice versa. These may significantly affect ETL process through the source_to_concept_map table.
</p>

<table>
  <tr>
   <td colspan="4" ><strong>Source data (various vocabularies*)</strong>
   </td>
   <td colspan="4" ><strong>OMOP CDM target (OMOP Extension)</strong>
   </td>
  </tr>
  <tr>
   <td><strong>source_concept_id</strong>
   </td>
   <td><strong>source_concept_name</strong>
   </td>
   <td><strong>source_value_concept_id</strong>
   </td>
   <td><strong>source_value_concept_name</strong>
   </td>
   <td><strong>event_concept_id</strong>
   </td>
   <td><strong>concept_name</strong>
   </td>
   <td><strong>value_as_concept_id</strong>
   </td>
   <td><strong>concept_name</strong>
   </td>
  </tr>
  <tr>
   <td rowspan="2" >4310250
   </td>
   <td rowspan="2" >Ex-smoker
   </td>
   <td rowspan="2" colspan="2" >NA
   </td>
   <td>1340204
   </td>
   <td>History of event
   </td>
   <td>903657
   </td>
   <td>Cigarette smoker
   </td>
  </tr>
  <tr>
   <td>903651
   </td>
   <td>Currently doesn't use tobacco or its derivatives
   </td>
   <td colspan="2" >NA
   </td>
  </tr>
  <tr>
   <td rowspan="2" >4203874
   </td>
   <td rowspan="2" >Smoking monitoring status
   </td>
   <td colspan="2" ><em>For cases when value is not mapped or not populated</em>
   </td>
   <td>NA
   </td>
   <td>NA
   </td>
   <td>NA
   </td>
   <td>NA
   </td>
  </tr>
  <tr>
   <td>4298794
   </td>
   <td>Smoker
   </td>
   <td>903657
   </td>
   <td>Cigarette smoker
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
</table>


<p>
* - this might be relevant to custom mapping vocabularies also
</p>
<p>
Please make sure that upcoming changes will be addressed in your ETLs and studies.
</p>