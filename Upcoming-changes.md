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
During this release we will focus on remapping of SNOMED concepts. It means that the smoking-related SNOMED terms themselves and other non-standard vocabularies that are currently mapped to those, will be mapped to new OMOP Extension concepts. These vocabularies include MedDRA, HCPCS, CPT4, CIEL and others.
</p>
<p>
Any other standard smoking-related concepts will also be remapped to new OMOP Extension concepts. The only exception is survey-like (question-answer type) data, such as LOINC. The mapping of this type of data is unlikely possible before the introduction of a <a href="https://forums.ohdsi.org/t/wide-mapping-table-in-vocabulary-problems-with-relationship/11469/26">wide mapping table</a>.
</p>
<p>
These changes affect smoking-related concept sets and cohorts built on currently standard SNOMED concepts. Briefly, The top concept of hierarchy is <a href="https://athena.ohdsi.org/search-terms/terms/903652">Findings of tobacco or its derivatives use or exposure</a>. Tobacco users are now defined according to the type of the product they use (Smokeless, Electronic, Cigarettes, Cigars, etc.), while cigarette smokers are also classified according to the severity of smoking (Trivial, Light, Moderate, Heavy, Very heavy). <a href="https://athena.ohdsi.org/search-terms/terms/903650">Cigarette pack-years smoked during life</a> concept is intended to capture the cumulative consumption of cigarettes.
</p>
<p>
Please note that in some cases post-coordination in <a href="https://github.com/OHDSI/Vocabulary-v5.0/wiki/Pre--and-Post-coordination-Modeling">data modeling</a> may be changed to pre-coordination and vice versa. These may significantly affect ETL process through the source_to_concept_map table.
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