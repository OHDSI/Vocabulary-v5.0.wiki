<h1><strong>MedDRA vocabulary</strong></h1>


<h2><strong>Overview</strong></h2>


<p>
The Medical Dictionary for Regulatory Activities (MedDRA) is a clinically validated international medical terminology thesaurus and adverse event classification dictionary used by regulatory authorities and the biopharmaceutical industry during the regulatory process, from pre-marketing (clinical research phase 0 to phase 3) to post-marketing activities (pharmacovigilance or clinical research phase 4), and for safety information data entry, retrieval, evaluation, and presentation. Products covered by the scope of MedDRA include pharmaceuticals, biologics, vaccines and drug-device combination products.
</p>
<h3><strong>Sources</strong></h3>


<p>
The source data is provided by:
</p>
<ol>

<li><a href="https://www.meddra.org/">MedDRA Website</a> that is supported by the International Council for Harmonisation of Technical Requirements for Pharmaceuticals for Human Use (ICH).

<li><a href="https://www.meddra.org/how-to-use/support-documentation/english">MedDRA Support Documentation</a>:

<li>MedDRA Term Selection: Points to Consider Release 4.21

<li>Redline of Changes to MedDRA Term Selection: Points to Consider Release 4.21

<li>MedDRA Data Retrieval and Presentation: Points to Consider Release 3.21

<li>Introductory Guide MedDRA Version 25.0

<li>Introductory Guide for Standardised MedDRA Queries (SMQs) Version 25.0

<li>Distribution File Format Version 25.0

<li><a href="http://mssotools.com/mssoweb/mdb/english_intguide_appendix_B.htm">MedDRA Concept Description</a>

<li><a href="https://confluence.ihtsdotools.org/display/RMT/SNOMED+CT+MedDRA+Simple+Map+package+Release+Notes+-+January+2021">SNOMED CT MedDRA Simple Map Package</a>
</li>
</ol>
<h3><strong>Transformation</strong></h3>


<p>
The procedures for transforming Concepts from the source to the OMOP Standard Vocabularies can be found <a href="https://github.com/OHDSI/Vocabulary-v5.0/tree/master/MedDRA">on the OHDSI GitHub</a>.
</p>
<h3><strong>Overall Structure</strong></h3>


<p>
The MedDRA dictionary is organized with a five-level hierarchy. The highest or broadest level is System Organ Class (SOC), further divided into High-Level Group Terms (HLGT), High-Level Terms (HLT), Preferred Terms (PT) and finally into the most granular Lowest Level Terms (LLT). 
</p>
<p>
Also, the MedDRA dictionary includes Standardised MedDRA Queries (SMQs). SMQs are groupings of terms that relate to a defined medical condition or area of interest.
</p>
<h3><strong>Concept Names</strong></h3>


<p>
MedDRA concepts have one distinct name per concept.
</p>
<h3><strong>Concept Code</strong></h3>


<p>
Concept codes are taken from the MedDRA codes (llt_code, pt_code, hlt_code, hlgt_code, soc_code from 1_low_level_term, 1_pref_term, 1_hlt_pref_term, 1_hltg_pref_term, 1_soc_term, respectively).
</p>
<h3><strong>Domains and Concept Classes</strong></h3>


<p>
The majority of MedDRA concepts are in the “Condition” domain (counts: 05/2022). 
</p>

<table>
  <tr>
   <td><strong>Domain</strong>
   </td>
   <td><strong>Count</strong>
   </td>
  </tr>
  <tr>
   <td>Condition
   </td>
   <td>86011
   </td>
  </tr>
  <tr>
   <td>Measurement
   </td>
   <td>11685
   </td>
  </tr>
  <tr>
   <td>Procedure
   </td>
   <td>8307
   </td>
  </tr>
  <tr>
   <td>Observation
   </td>
   <td>2298
   </td>
  </tr>
</table>


<p>
The MedDRA concepts are composed from the following Concept Classes.
</p>

<table>
  <tr>
   <td><strong>Class</strong>
   </td>
   <td><strong>Count</strong>
   </td>
   <td><strong>Notes</strong>
   </td>
  </tr>
  <tr>
   <td>SOC
   </td>
   <td>27
   </td>
   <td>System Organ Class - the highest level of MedDRA hierarchy
   </td>
  </tr>
  <tr>
   <td>HLGT
   </td>
   <td>352
   </td>
   <td>High-Level Group Terms
   </td>
  </tr>
  <tr>
   <td>HLT
   </td>
   <td>1810
   </td>
   <td>High-Level Terms
   </td>
  </tr>
  <tr>
   <td>PT
   </td>
   <td>25433
   </td>
   <td>Preferred Terms
   </td>
  </tr>
  <tr>
   <td>LLT
   </td>
   <td>80679
   </td>
   <td>Lowest Level Terms
   </td>
  </tr>
</table>


<p>
MedDRA domain and concept classes were assigned pursuant to the following criteria:
</p>

<table>
  <tr>
   <td>
    <strong>Source</strong>
   </td>
   <td>
    <strong>Dependencies</strong>
   </td>
   <td>
    <strong>Domain</strong>
   </td>
   <td>
    <strong>Concept Class</strong>
   </td>
  </tr>
  <tr>
   <td rowspan="4" >
    <strong>MedDRA soc_term table</strong>
   </td>
   <td>
    “soc_name” field value contains 'Investigations'
   </td>
   <td>
    Measurement
   </td>
   <td rowspan="4" >
    SOC
   </td>
  </tr>
  <tr>
   <td>
    soc_name field value contains IN ('Product issues', 'Social circumstances'	)
   </td>
   <td>
    Observation
   </td>
  </tr>
  <tr>
   <td>
    “soc_name” field value contains  'Surgical and medical procedures'
   </td>
   <td>
    Procedure
   </td>
  </tr>
  <tr>
   <td>
    “soc_name” field value contains 'disorders|Infections|Neoplasms|Injury, poisoning and procedural complications|Pregnancy, puerperium and perinatal conditions'
   </td>
   <td>
    Condition
   </td>
  </tr>
  <tr>
   <td rowspan="4" >
    <strong>MedDRA hlgt_pref_term table</strong>
   </td>
   <td>
    “hlgt_name” field value contains 'Therapeutic and nontherapeutic effects (excl toxicity)'
<p>

    OR
<p>

    soc_name IN (	'Product issues', 'Social circumstances') 
   </td>
   <td>
    Observation
   </td>
   <td rowspan="4" >
    HLGT
   </td>
  </tr>
  <tr>
   <td>
    “soc_name” field value contains 'disorders|Infections|Neoplasms|Injury, poisoning and procedural complications|Pregnancy, puerperium and perinatal conditions'
   </td>
   <td>
    Condition
   </td>
  </tr>
  <tr>
   <td>
    “soc_name” field value contains 'Surgical and medical procedures'
   </td>
   <td>
    Procedure
   </td>
  </tr>
  <tr>
   <td>
    “soc_name” field value contains 'Investigations'
   </td>
   <td>
    Measurement
   </td>
  </tr>
  <tr>
   <td rowspan="4" >
    <strong>MedDRA hlt_pref_term table</strong>
   </td>
   <td>
    “hlt_name” field value contains 'exposures|Physical examination procedures and organ system status'
<p>

    OR
<p>

    “hlgt_name” field value contains 'Therapeutic and nontherapeutic effects (excl toxicity)'
<p>

    OR
<p>

    “soc_name” IN ('Product issues', 'Social circumstances')
   </td>
   <td>
    Observation
   </td>
   <td rowspan="4" >
    HLT
   </td>
  </tr>
  <tr>
   <td>
    “hlt_name” field value contains 'histopathology|imaging|procedure' 
<p>

    OR
<p>

    “soc_name” contains 'Surgical and medical procedures'
   </td>
   <td>
    Procedure
   </td>
  </tr>
  <tr>
   <td>
    “hlt_name” field value contains 'Gene mutations and other alterations NEC'
<p>

    OR
<p>

    “soc_name” contains 'Investigations'
   </td>
   <td>
    'Measurement'
   </td>
  </tr>
  <tr>
   <td>
    “soc_name” field value contains 'disorders|Infections|Neoplasms|Injury, poisoning and procedural complications|Pregnancy, puerperium and perinatal conditions'
   </td>
   <td>
    Condition
   </td>
  </tr>
  <tr>
   <td rowspan="4" >
    <strong>MedDRA pref_term table</strong>
   </td>
   <td>
    “pt_name” field value contains 'monitoring|centesis|imaging|screen'
<p>

    OR
<p>

    “hlt_name” contains 'histopathology|imaging|procedure' 
<p>

    OR
<p>

    “soc_name” contains 'Surgical and medical procedures'
   </td>
   <td>
    Procedure
   </td>
   <td rowspan="4" >
    PT
   </td>
  </tr>
  <tr>
   <td>
    “hlt_name” field value contains 'exposures|Physical examination procedures and organ system status'
<p>

    OR
<p>

    “hlgt_name” contains 'Therapeutic and nontherapeutic effects (excl toxicity)'
<p>

    OR
<p>

    “soc_name” IN ('Product issues', 'Social circumstances'	)
   </td>
   <td>
    Observation
   </td>
  </tr>
  <tr>
   <td>
    “hlt_name” field value contains 'Gene mutations and other alterations NEC' 
<p>

    OR
<p>

    “soc_name” contains  'Investigations'
   </td>
   <td>
    Measurement
   </td>
  </tr>
  <tr>
   <td>
    “soc_name” field contains 'disorders|Infections|Neoplasms|Injury, poisoning and procedural complications|Pregnancy, puerperium and perinatal conditions'
   </td>
   <td>
    Condition
   </td>
  </tr>
  <tr>
   <td rowspan="4" >
    MedDRA <strong>low_level_term table</strong>
   </td>
   <td>“soc_name” field value contains 'disorders|Infections|Neoplasms|Injury, poisoning and procedural complications|Pregnancy, puerperium and perinatal conditions'
   </td>
   <td>
    Condition
   </td>
   <td rowspan="4" >LLT
   </td>
  </tr>
  <tr>
   <td> “pt_name” field value contains:
<p>

    'Monitoring|centesis|imaging|screen' 
<p>

    OR  
<p>

    “hlt_name” contains  'histopathology|imaging|procedure' 
<p>

    OR 
<p>

    “soc_name” contains 'Surgical and medical procedures'				
   </td>
   <td>
    Procedure
   </td>
  </tr>
  <tr>
   <td>
    “hlt_name” field value contains 'exposures|Physical examination procedures and organ system status'  
<p>

    OR
<p>

     “hlgt_name” contains  'Therapeutic and nontherapeutic effects (excl toxicity)' 
<p>

    OR
<p>

    “soc_name” IN ('Product issues', 'Social circumstances') 
   </td>
   <td>
    Observation
   </td>
  </tr>
  <tr>
   <td>
    “hlt_name” field value contains 'Gene mutations and other alterations NEC'
<p>

    OR 
<p>

    “soc_name” contains 'Investigations'	
   </td>
   <td>
    Measurement
   </td>
  </tr>
</table>


<h3><strong>Concept Relationships</strong></h3>


<p>
Relationships are defined within MedDRA and between MedDRA and SNOMED. 
</p>
<h3><strong>1. Internal MedDRA relationships</strong></h3>


<p>
A purpose of Internal MedDRA relationships is to build a MedDRA Hierarchy, which makes it easier to sort and browse the database for flexible data retrieval and for the clear presentation of data. The five-level structure of this terminology provides options for retrieving data by specific or broad groupings, according to the level of specificity required. The Lowest Level Term (LLT) level provides maximum specificity. 
</p>

<table>
  <tr>
   <td><strong>Relationship (reverse relationship)</strong>
   </td>
   <td><strong>From</strong>
   </td>
   <td><strong>To</strong>
   </td>
   <td><strong>Count</strong>
   </td>
  </tr>
  <tr>
   <td>Is a
   </td>
   <td>Descendant MedDRA Class
   </td>
   <td>Ancestor MedDRA Class
   </td>
   <td>99309
   </td>
  </tr>
  <tr>
   <td>Subsumes
   </td>
   <td>Ancestor MedDRA Class
   </td>
   <td>Descendant MedDRA Class
   </td>
   <td>129933
   </td>
  </tr>
  <tr>
   <td>MedDRA contained in SMQ (MedDRA)<br>(SMQ consists of MedDRA (MedDRA))
   </td>
   <td>MedDRA
   </td>
   <td>SMQ
   </td>
   <td>16633
   </td>
  </tr>
</table>


<h3><strong>2. External MedDRA relationships</strong></h3>


<p>
Most MedDRA concepts are Classifications or non-Standard concepts which means that they are mapped to the respective Standard concepts defined by the vocabulary team. Technically, they have single (1-to-1) or several (1-to-many) “Maps to” relationships in the concept_relationship_table. The purpose of External MedDRA relationships to SNOMED is to map them with Standard concepts (such as SNOMED) and use them for analysis in OHDSI models. 
</p>
<p>
Current external MedDRA relationships:
</p>

<table>
  <tr>
   <td>Relationship 
   </td>
   <td>Count
   </td>
  </tr>
  <tr>
   <td>Maps to
   </td>
   <td>13416
   </td>
  </tr>
  <tr>
   <td>Maps to value
   </td>
   <td>841
   </td>
  </tr>
  <tr>
   <td>MedDRA-SNOMED eq
   </td>
   <td>18005
   </td>
  </tr>
  <tr>
   <td>MedDRA-HOI (health outcomes of interest)
   </td>
   <td>363
   </td>
  </tr>
  <tr>
   <td>MedDRA-ICD9CM
   </td>
   <td>16767
   </td>
  </tr>
</table>


<p>


<p id="gdcalert1" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image1.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert2">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


<img src="images/image1.png" width="" alt="alt_text" title="image_tooltip">

</p>
<h2><strong>Instructions for ETL</strong></h2>


<p>
Most MedDRA concepts are Classifications or non-Standard concepts. That means they have to be mapped to the corresponding Standard Concepts using the CONCEPT_RELATIONSHIP table ("Maps to" and occasionally "Maps to value" records). Most of them are mapped to single SNOMED Concepts, generating one-to-one records in the CONCEPT_RELATIONSHIP table, but some of them create multiple records or have mappings to other domains.
</p>