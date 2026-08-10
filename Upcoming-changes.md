<h1><strong>2026 August Release</strong></h1>
 
<h2>New content addition</h2>
<p>In August 2026 release we add the following content:</p>
<ul>
  <li>Two new vocabularies for rare diseases: ORPHAcode and Mondo.</li>
  <li>A standard Episode concept for Pregnancy.</li>
  <li>Two UCUM units for audiology measures.</li>
</ul>
 
<h2>Vocabulary version refresh</h2>
<table>
  <thead>
    <tr>
      <th><strong>Vocabulary</strong></th>
      <th><strong>Version</strong></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Cancer Modifier</td>
      <td>2026-07-22</td>
    </tr>
    <tr>
      <td>CPT4</td>
      <td>2026 AA UMLS</td>
    </tr>
    <tr>
      <td>CVX</td>
      <td>2025-04-09</td>
    </tr>
    <tr>
      <td>HCPCS</td>
      <td>2026-07-01</td>
    </tr>
    <tr>
      <td>HPO</td>
      <td>2026-06-23</td>
    </tr>
    <tr>
      <td>ICD10CM</td>
      <td>FY2027</td>
    </tr>
    <tr>
      <td>ICD10GM</td>
      <td>2026</td>
    </tr>
    <tr>
      <td>ICD10PCS</td>
      <td>FY2027</td>
    </tr>
    <tr>
      <td>LOINC</td>
      <td>LOINC 2.82</td>
    </tr>
    <tr>
      <td>MedDRA</td>
      <td>2026-05-25</td>
    </tr>
    <tr>
      <td>NAACCR</td>
      <td>NAACCR v26</td>
    </tr>
    <tr>
      <td>OMOP Genomic</td>
      <td>2024-02-16</td>
    </tr>
    <tr>
      <td>RxNorm</td>
      <td>2026-06-01</td>
    </tr>
    <tr>
      <td>RxNorm Extension</td>
      <td>2026-06-05</td>
    </tr>
    <tr>
      <td>SNOMED</td>
      <td>2026-02-01 SNOMED CT International; 2026-03-01 SNOMED CT US; 2026-04-08 SNOMED CT UK</td>
    </tr>
    <tr>
      <td>SNOMED Veterinary</td>
      <td>2026-03-31</td>
    </tr>
    <tr>
      <td>VANDF/VA Class</td>
      <td>RxNorm 2026-06-01</td>
    </tr>
  </tbody>
</table>
 
<h2>Concept-level changes</h2>
<ul>
  <li>We destandardize and deprecate Nebraska Lexicon vocabulary and map it to SNOMED.</li>
</ul>
 
<h2>Relationship-level changes</h2>
<ul>
  <li>As a part of RxNorm Extension cleanup more than 1k concepts will be destandardized and mapped to their duplicates.</li>
  <li>We introduced replacement links (<em>Concept replaced by</em>) in CPT4 (<em>see details below in the vocabulary-centric version</em>).</li>
  <li>As a part of complex community contribution by the Oncology WG, a significant remodelling of onco-related SNOMED and LOINC content is expected (<em>see details below in the vocabulary-centric version</em>)</li>
</ul>

<h3> For more advanced users, we have created a more detailed, vocabulary-focused version of the upcoming changes. Please find it below:</h3>

<details>
<summary>Click here to expand</summary>
 
<h1><strong>2026 August Release. Vocabulary-centric version</strong></h1>
 
<h2>CPT4</h2>
<ul>
  <li>CPT4 will be updated according to the <strong>2026 AA</strong> version of UMLS and include 335 new concepts.</li>
  <li>We introduce replacement links (<em>Concept replaced by</em>) from temporary Category III codes to their permanent Category I equivalents.</li>
</ul>
 

<h2>CVX</h2>
<ul>
  <li>CVX vocabulary will be updated with the <strong>2025-04-09 version</strong>: 1 new concept will be added.</li>
</ul>
 
<h2>Episode</h2>
<p>Following the Community's request we add a new Episode concept for Pregnancy:</p>
<table>
  <thead>
    <tr>
      <th><strong>concept_id</strong></th>
      <th><strong>concept_code</strong></th>
      <th><strong>concept_name</strong></th>
      <th><strong>domain_id</strong></th>
      <th><strong>concept_class_id</strong></th>
      <th><strong>vocabulary_id</strong></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>33164</td>
      <td>OMOP5584952</td>
      <td>Pregnancy</td>
      <td>Episode</td>
      <td>Episode of Care</td>
      <td>Episode</td>
    </tr>
  </tbody>
</table>
 
<h2>HCPCS</h2>
<ul>
  <li>HCPCS will be updated to the <strong>July 2026</strong> version of the source. 104 new concepts will be added. No major changes are expected.</li>
  <li>No code reuse has been detected</li>
</ul>
 
<h2>ICD10PCS</h2>
<ul>
  <li>ICD10PCS has been updated to the <strong>2027</strong> version of the source. No major changes are expected.</li>
</ul>
 
<h2>ICD Family</h2>
<ul>
  <li><strong>ICD10CM</strong> will be updated to the 2027 version.</li>
  <li><strong>ICD10GM</strong> will be updated to the 2026 version of the source.</li>
</ul>
<p>Existing mappings for the following ICD vocabularies will be updated and improved:</p>
<ul>
  <li><strong>ICD10</strong></li>
  <li><strong>ICD9CM</strong></li>
  <li><strong>ICD10CN</strong></li>
  <li><strong>KCD7</strong></li>
  <li><strong>CIM10</strong></li>
</ul>
 
<h2>LOINC</h2>
<ul>
  <li>LOINC will be updated to the <strong>2.82</strong> version of the source. No major changes are expected.</li>
  <li>441 LOINC question-answer pairs are introduced to represent oncology findings where the complete clinical meaning is carried by the combination of a LOINC question and its answer rather than by either component alone.</li>
  <li>399 LOINC - Cancer Modifier and 25 LOINC - OMOP Genomic mappings are added as a part of oncology data remodelling.</li>
</ul>
 
<h2>MedDRA</h2>
<ul>
  <li>MedDRA will be updated to the <strong>29.0</strong> version of the source. No major changes are expected.</li>
</ul>
 
<h2>RxNorm and RxNorm Extension</h2>
<ul>
  <li>RxNorm will be updated to the <strong>June 2026</strong> version of the source.</li>
  <li>As a part of RxNorm Extension cleanup more than 1k concepts will be destandardized and mapped to their duplicates.</li>
</ul>
 
<h2>SNOMED</h2>
<ul>
  <li>SNOMED will be updated according to the following versions of its modules:</li>
</ul>
<p>2026-02-01 SNOMED CT International<br/>
2026-03-01 SNOMED CT US Edition<br/>
2026-04-08 SNOMED CT UK Edition</p>
<ul>
  <li>About 3,5k mappings to Cancer Modifier, OMOP Genomic, Episode will be added as a part of oncology data remodelling.</li>
</ul>

<h2>UCUM</h2>
<ul>
  <li>Two new units will be added on the community's request:</li>
</ul>
<table>
  <thead>
    <tr>
      <th><strong>concept_id</strong></th>
      <th><strong>concept_code</strong></th>
      <th><strong>concept_name</strong></th>
      <th><strong>domain_id</strong></th>
      <th><strong>concept_class_id</strong></th>
      <th><strong>vocabulary_id</strong></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>33165</td>
      <td>daPa</td>
      <td>decapascal</td>
      <td>Unit</td>
      <td>Unit</td>
      <td>UCUM</td>
    </tr>
    <tr>
      <td>33166</td>
      <td>mS</td>
      <td>millisiemens</td>
      <td>Unit</td>
      <td>Unit</td>
      <td>UCUM</td>
    </tr>
  </tbody>
</table>
 
<h2>VANDF/VA Class</h2>
<ul>
  <li>VANDF and VA Class vocabularies will be updated to their <strong>June 2026</strong> version. No major changes are expected.</li>
</ul>
 
<h2>Source vocabularies</h2>
<p>Mapping of the following source vocabularies will be propagated:</p>
<ul>
  <li>AMT</li>
  <li>ATC</li>
  <li>CIEL</li>
  <li>CDISC</li>
  <li>CTD</li>
  <li>DA_France</li>
  <li>EDI</li>
  <li>GGR</li>
  <li>GRR</li>
  <li>Gemscript</li>
  <li>HemOnc</li>
  <li>ICD9Proc</li>
  <li>ICD9ProcCN</li>
  <li>ICDO3</li>
  <li>LPD_Australia</li>
  <li>MeSH</li>
  <li>NCCD</li>
  <li>OMOP Invest Drugs</li>
  <li>OPCS4</li>
  <li>OPS</li>
  <li>OXMIS</li>
  <li>OncoTree</li>
  <li>Read</li>
  <li>SUS</li>
  <li>UK Biobank</li>
  <li>dm+d</li>
</ul>
<p>All vocabularies will include mapping improvements.</p>
</details>
 
<h2>Community Contribution</h2>
<p>In August 2026, we expect the following Contributions to be implemented:</p>
<ul>
  <li><strong>Complex contribution by Oncology WG</strong>, which will include updates of Cancer Modifier, OMOP Genomic and NAACCR vocabularies and refresh of cancer-related vocabulary content and mappings.</li>
  <li><strong>SNOMED Veterinary</strong> refresh by Loyd Wayde Shipman.</li>
  <li>A new <strong>Mondo</strong> vocabulary will be introduced by the Monarch Initiative / TISLab team at the University of North Carolina at Chapel Hill team in collaboration with the Rare Disease WG and Thesaurus Health team.</li>
  <li>A new <strong>ORPHAcode</strong> vocabulary will be introduced by the Inserm US14, Orphanet team.</li>
  <li><strong>Simple community contribution</strong> will include mapping improvements for the ICD vocabularies.</li>
</ul>

<h1>2026 February release</h1>
<h2>New content addition</h2>

<ol>

<li>New source vocabulary HPO will be introduced as a part of the Community Contribution initiative.</li>

<li>One standard concept will be added to Type Concept vocabulary as per the Community’s request.</li>

<li>Three standard concepts will be added to OMOP Extension vocabulary as per the Community’s request.</li>
</ol>
<h2>Vocabulary version refresh</h2>

<table>
  <tr>
   <td><strong>Vocabulary</strong>
   </td>
   <td><strong>Version </strong>
   </td>
  </tr>
  <tr>
   <td>ATC
   </td>
   <td>2026-02-01
   </td>
  </tr>
  <tr>
   <td>CIEL
   </td>
   <td>2025-11-20
   </td>
  </tr>
  <tr>
   <td>CPT4
   </td>
   <td>2025AB UMLS
   </td>
  </tr>
  <tr>
   <td>CVX
   </td>
   <td>2025-11-12
   </td>
  </tr>
  <tr>
   <td>EDI
   </td>
   <td>2026-01-15
   </td>
  </tr>
  <tr>
   <td>HCPCS 
   </td>
   <td>2026-01-01
   </td>
  </tr>
  <tr>
   <td>OMOP Extension
   </td>
   <td>2026-02-02
   </td>
  </tr>
  <tr>
   <td>RxNorm
   </td>
   <td>2026-01-05
   </td>
  </tr>
  <tr>
   <td>RxNorm Extension
   </td>
   <td>2026-01-14
   </td>
  </tr>
  <tr>
   <td>Type Concept
   </td>
   <td>2026-02-02
   </td>
  </tr>
  <tr>
   <td>VANDF/VA Class
   </td>
   <td>2026-01-05
   </td>
  </tr>
</table>

<h2>Concept-level changes</h2>

<ul>

<li>During the release, we will perform large-scale deduplication of RxNorm Extension concepts within the vocabulary itself, as well as mapping duplicates between RxNorm Extension and RxNorm. This will lead to de-standartization of 27k RxNorm Extension concepts.</li>

<li>We will revise the concept name processing for the ATC 5th classes (<em>see vocabulary-centric version below</em>). </li>
</ul>

<h2>Relationship-level changes</h2>
<ul>
<li> During RxNorm Extension deduplication, we will map de-standardized concepts to their standard equivalents. Using our function <i>AddPropagatedHierarchyMapsTo</i>, we will also restore hierarchical relationships so that deduplication will not result in the appearance of new orphans.
</ul>
<h3> For more advanced users, we have created a more detailed, vocabulary-focused version of the upcoming changes. Please find it below:</h3>

<details>
<summary>Click here to expand</summary>
<h1><strong>2026 February Release. Vocabulary-centric version</strong></h1>



<h2><strong>ATC</strong></h2>

<ul>
<li>The Anatomical Therapeutic Chemical (ATC) classification will be updated to its <strong>February 2026</strong> source version. This update will include the addition of 99 classificational concepts: 96 new ATC 5th level concepts and 3 new ATC 4th level concepts.</li>
</ul>
<ul>
<li>A revision of how concept names are processed for ATC 5th classes will be implemented:</li>
<ol>
<li><strong>Source-Provided Routes:</strong> The administration routes explicitly provided by the source will be retained in the concept name.</li>

<li><strong>Hierarchical Route Assignment (Unambiguous Cases):</strong> For ATC concepts lacking a specified route, we will assign a route where the hierarchy allows for an unambiguous determination.</li> 
<ul> 
<li><em>Example:</em> ATC 5th codes nested under <em>A01AB, ‘Anti-infectives and antiseptics for local oral treatment’</em>, will be automatically assigned the ‘<strong><em>local oral</em></strong>’ administration route.</li> 
</ul>

<li><strong>No Route Assignment (Ambiguous Cases):</strong> If the concept's hierarchy does not allow for a clear determination of the administration route, this information will not be added to the concept name.</li> 
<ul>
 
<li><em>Example:</em> The ATC 4th concept <em>C04AX, Other peripheral vasodilators,</em> includes both orally and parenterally administered drugs. Therefore, the route will not be specified for the subordinate ATC 5th concepts unless it is provided by the source.</li> 
</ul> </ol>
</ul>
<ul>
<li><strong>Route Combination Transformation Change:</strong> Effective with this release, the source-asserted route combination of ‘oral, parenteral’ will <strong>no longer</strong> be transformed to ‘systemic’. This change will result in corresponding updates to the concept names.
</ul>
<table>
  <tr>
   <td>
<strong>ATC class</strong></li>
</ul>
   </td>
   <td><strong>Current concept name</strong>
   </td>
   <td><strong>New concept name</strong>
   </td>
  </tr>
  <tr>
   <td>L04AA06
   </td>
   <td>mycophenolic acid; systemic
   </td>
   <td>mycophenolic acid; oral, parenteral
   </td>
  </tr>
  <tr>
   <td>N03AA02
   </td>
   <td>phenobarbital; systemic
   </td>
   <td>phenobarbital; oral, parenteral
   </td>
  </tr>
</table>


<h2><strong>CPT4</strong></h2>


<ul>

<li>CPT4 will be updated according to the <strong>2025AB </strong>version of UMLS. This refresh will not include any new concepts.</li>

<li>Deprecated by the source concepts mapped to standard and de-standardized will be invalidated <em>(invalid_reason = ‘D’)</em>.</li>

<li>We will refine the concept names assignment for Therapeutic Drug Assays as follows:</li>
</ul>

<table>
  <tr>
   <td><strong>concept_code</strong>
   </td>
   <td><strong>Current concept name</strong>
   </td>
   <td><strong>New concept name</strong>
   </td>
  </tr>
  <tr>
   <td>80150
   </td>
   <td>Amikacin
   </td>
   <td>Measurement of amikacin
   </td>
  </tr>
  <tr>
   <td>80169
   </td>
   <td>Everolimus
   </td>
   <td>Measurement of everolimus
   </td>
  </tr>
</table>


<h2><strong>CVX</strong></h2>


<ul>

<li>CVX vocabulary will be updated with the <strong>November 12, 2025 version</strong>: 2 new concepts will be added.</li>
</ul>
<h2><strong>EDI</strong></h2>


<ul>

<li>EDI will be refreshed to its <strong>January 2026</strong> version of the source, and 4,7k concepts will be added.</li>
</ul>
<h2><strong>HCPCS</strong></h2>


<ul>

<li>HCPCS will be updated to the<strong> January 2026</strong> version of the source. 236 new concepts will be added: 138 concepts will be added as standard, 98 concepts will be added as non-standard and mapped to the standard concepts in the respective domain.</li>

<li>Deprecated by the source concepts mapped to standard and de-standardized will be invalidated <em>(invalid_reason = ‘D’)</em>.</li>
</ul>
<h2><strong>OMOP Extension</strong></h2>


<ul>

<li>During the Feb 2026 release, we will update OMOP Extension with the following changes implemented:</li>

<li>10 OMOP Extension concepts in the Staging/Scales concept class will be de-standardized and mapped to the standard SNOMED equivalents. </li>

<li><em>3 standard concepts</em> will be added at the Community’s request:</li>
</ul>

<table>
  <tr>
   <td><strong>concept_id</strong>
   </td>
   <td><strong>concept_name</strong>
   </td>
   <td><strong>domain_id</strong>
   </td>
  </tr>
  <tr>
   <td>723167
   </td>
   <td>BRVA OD chart agnostic, letters read, distance or near, with or without pinhole
   </td>
   <td>Measurement
   </td>
  </tr>
  <tr>
   <td>723168
   </td>
   <td>BRVA OS chart agnostic, letters read, distance or near, with or without pinhole
   </td>
   <td>Measurement
   </td>
  </tr>
  <tr>
   <td>723169
   </td>
   <td>BRVA OU chart agnostic, letters read, distance or near, with or without pinhole
   </td>
   <td>Measurement
   </td>
  </tr>
</table>


<h2><strong>RxNorm and RxNorm Extension</strong></h2>


<ul>

<li>RxNorm will be updated to the <strong>January 2026</strong> version of the source.</li>

<li>27k RxNorm Extension concepts will be de-standardized and mapped as a result of large-scale deduplication of RxNorm Extension.</li>
</ul>
<h2><strong>Type Concept</strong></h2>


<ul>

<li>One standard concept will be added to Type Concept vocabulary as per the Community’s request:</li>
</ul>

<table>
  <tr>
   <td><strong>concept_id</strong>
   </td>
   <td><strong>concept_name</strong>
   </td>
   <td><strong>domain_id</strong>
   </td>
  </tr>
  <tr>
   <td>723166
   </td>
   <td>Obituary
   </td>
   <td>Type Concept
   </td>
  </tr>
</table>


<h2><strong>VANDF/VA Class</strong></h2>


<ul>

<li>VANDF and VA Class vocabularies will be updated to their January 2026 version, and 1336 new VANDF concepts will be added.</li>

<li>We enhanced our mapping scripts and added 3k mappings to RxNorm.</li>
</ul>
<h2><strong>Source vocabularies</strong></h2>

Mapping of the following source vocabularies will be updated:

<ul>

<li>AMIS</li>

<li>AMT</li>

<li>BDPM</li>

<li>CDISC</li>

<li>CTD</li>

<li>CDISC</li>

<li>DA_France</li>

<li>DPD</li>

<li>GGR</li>

<li>GRR</li>

<li>Gemscript</li>

<li>HemOnc</li>

<li>ICD10PCS</li>

<li>JMDC</li>

<li>KDC</li>

<li>LPD_Australia</li>

<li>NCCD</li>

<li>OMOP Invest Drugs</li>

<li>SNOMED Veterinary</li>

<li>UK Biobank</li>

<li>dm+d</li>
</ul>
<p>
All vocabularies will include mapping improvements.
</p>
<h2>Community Contribution</h2>


<p>
In February 2026, we expect the following Contributions to be implemented:
</p>
<ul>

<li>CIEL update as a complex Community Contribution by Andrew Kanter and the Thesaurus Health team.</li>

<li>A new HPO vocabulary (HPO v2025-11-24) will be introduced by the University of North Carolina at Chapel Hill team in collaboration with the Thesaurus Health team.</li>

<li>Improvement of the ICD-family vocabularies mapping submitted by the Community members via a simple Community Contribution pipeline.</li>
</details>


<h1><strong>2025 August Release</strong></h1>

<h2>1. New content addition</h2>

<ul>

<li>New source vocabulary <strong>SINGAPORE COHORTS</strong> will be introduced as a part of the Community Contribution initiative.</li>

<li>A list of standard concepts for <strong>Race and Ethnicity</strong> vocabularies will be added as a part of the initiative to collect races and ethnicities across the Community.</li>
</ul>
<h2>2. Vocabulary version refresh</h2>


<table>
  <tr>
   <td><strong>Vocabulary</strong>
   </td>
   <td><strong>Vocabulary Module</strong>
   </td>
   <td><strong>Version</strong>
   </td>
  </tr>
  <tr>
   <td>CPT4
   </td>
   <td>NA
   </td>
   <td>2025AA UMLS
   </td>
  </tr>
  <tr>
   <td>CVX
   </td>
   <td>NA
   </td>
   <td>2025-05-02
   </td>
  </tr>
  <tr>
   <td>dm+d
   </td>
   <td>NA
   </td>
   <td>6.0.0, 2025-06-02
   </td>
  </tr>
  <tr>
   <td>HCPCS 
   </td>
   <td>NA
   </td>
   <td>July 2025
   </td>
  </tr>
  <tr>
   <td>ICD10CM
   </td>
   <td>NA
   </td>
   <td>2026
   </td>
  </tr>
  <tr>
   <td>ICD10PCS
   </td>
   <td>NA
   </td>
   <td>2026 
   </td>
  </tr>
  <tr>
   <td>LOINC 
   </td>
   <td>NA
   </td>
   <td>2.80, June 2025
   </td>
  </tr>
  <tr>
   <td>MedDRA
   </td>
   <td>NA
   </td>
   <td>28.0, March 2025
   </td>
  </tr>
  <tr>
   <td>NUCC
   </td>
   <td>NA
   </td>
   <td>25.0
   </td>
  </tr>
  <tr>
   <td>RxNorm
   </td>
   <td>NA
   </td>
   <td>2025-06-02
   </td>
  </tr>
  <tr>
   <td>SNOMED 
   </td>
   <td>SNOMED CT International
   </td>
   <td>2025-02-01
   </td>
  </tr>
  <tr>
   <td>SNOMED 
   </td>
   <td>SNOMED CT US Edition
   </td>
   <td>2025-03-01
   </td>
  </tr>
  <tr>
   <td>SNOMED 
   </td>
   <td>SNOMED CT UK Edition
   </td>
   <td>2025-04-09
   </td>
  </tr>
</table>


<h2>3. Concept-level changes</h2>

<p>
No major concept-level changes are expected during this release.
</p>
<h2>4. Relationship-level changes</h2>

<details>
<summary>Click here to expand</summary>
<p>
<ul>

<li>To ensure better mapping consistency, we will no longer maintain legacy replacement links in SNOMED. Starting from this release, there will be only one replacement link per upgraded concept - the latest one provided by the source. This will prevent us from redundant multiple mappings following the multiple replacement links and allow us to establish fully automated, smooth mapping propagation without manual curation of the replacement relationships.</li>
</ul>
</p>
</details>

<p>
<h3> For more advanced users, we have created a more detailed, vocabulary-focused version of the upcoming changes. Please find it below:</h3>
<details>
<summary>Click here to expand</summary>
<h1><strong>2025 August Release. Vocabulary-centric version</strong></h1>


<ol>

<h3><strong>CPT4</strong></h3>
<ul>
<li>CPT4 will be updated according to the <strong>2025AA </strong>version of UMLS</li>

<li>Four immunization codes <em>(90382, 90612, 90613, 90635)</em> effective from July 2025 will be added manually and mapped to the standard concepts in the Drug domain.</li>
</ul>
<h3><strong>CVX</strong></h3>
<ul>
<li>CVX vocabulary will be updated with the <strong>May 02, 2025 version</strong>: 5 new concepts will be added.</li>
</ul>
<h3><strong>HCPCS</strong></h3>
<ul>
<li>HCPCS will be updated to the<strong> July 2025</strong> version of the source:</li>

<li>66 concepts will be added as standard</li>

<li>62 drug concepts will be added as non-standard and mapped to the standard concepts in the Drug domain.</li>
</ul>
<h3><strong>ICD10PCS</strong></h3>
<ul>
<li>ICD10PCS will be updated to the <strong>2026 </strong>version of the source:</li>

<li>194 concepts will be added as standard</li>

<li>18 drug concepts will be added as non-standard and mapped to the standard concepts in the Drug domain.</li>
</ul>
<h3><strong>LOINC</strong></h3>
<ul>
<li>LOINC vocabulary has been updated to its <strong>2.80 June 2025</strong> version.</li>

<li>We continue the expansion of the LOINC - SNOMED hierarchy. In this release, we added more links between LOINC and SNOMED in the Lab tests area, including COVID-19. </li>
</ul>
<h3><strong>MedDRA</strong></h3>
<ul>
<li>MedDRA will be updated to source <strong>version 28.0</strong>.</li>

<li>Approximately 2,000 concepts within the MedDRA-SNOMED / OMOP Extension hierarchy will undergo changes, primarily affecting those with `concept_class_id LLT`, due to identified discrepancies.</li>

<li>Around 100 concepts will be remapped as a result of the SNOMED update.</li>
</ul>
<h3><strong>NUCC</strong></h3>
<ul>
<li>Following the Community request, NUCC will be updated to <strong>version 25.0</strong>. 25 new concepts will be added.</li>
</ul>
<h3><strong>RxNorm and RxNorm Extension</strong></h3>
<ul>
<li>RxNorm will be updated to the <strong>June 2025</strong> version of the source.</li>

<li>159 deprecated RxNorm concepts, which previously lacked replacement links, will be mapped to their standard equivalents in the RxNorm Extension (RxE) vocabulary.</li>

</ul>
<h3><strong>SNOMED package</strong></h3>
<ul>
<li>SNOMED has been updated according to the following versions of its modules:
<ul>
 
<li>2025-02-01 SNOMED CT International;</li>
 
<li>2025-03-01 SNOMED CT US Edition;</li>
 
<li>2025-04-09 SNOMED CT UK Edition.</li> 
</ul>

<li>To ensure better mapping consistency, from this release, we will maintain and propagate only one replacement link per upgraded concept, the latest one provided by the source. This will prevent us from redundant multiple mappings following the multiple replacement links and allow us to establish fully automated, smooth mapping propagation without manual curation of the replacement relationships.</li>

<li>15k of SNOMED drug concepts will be mapped to the standard equivalents in the Drug domain.</li>
</ul>
<h3><strong>ICD Family</strong></h3>
<p>
<ul>
<li><strong>ICD10CM </strong></li>
<p>
<ul>
<li>The vocabulary will be updated to the 2026 version.</li>
<li>Existing mappings have been updated following the:</li>
<ol>
<li>SNOMED update</li>
<li>Community Contribution integration</li>
</ol>
</ul>
<p>
<li><strong>ICD10</strong></li>
</p>
<ul>
<li>Existing mappings will be updated following the:</li>
<ol>
<li>SNOMED update</li>
<li>Community Contribution integration</li>
</ol>
</ul>
<p>
<li><strong>ICD9CM</strong></li>
</p>
<ul>
<li>Existing mappings will be updated following the:</li>
<ol>
<li>SNOMED update</li>
<li>Community contribution integration</li>   
</ol>
</ul>
<p>
<li><strong>ICD10GM</strong></li>
</p>
<ul>
<p>
Existing mappings will be propagated following the SNOMED update.
</p>
</ul>
<p>
<li><strong>ICD10CN:</strong></li>
</p>
<ul>
<p>
Existing mappings will be propagated following the SNOMED update.
</p>
</ul>
<p>
<li><strong>KCD7</strong></li>
</p>
<ul>
<p>
Existing mappings will be propagated following the SNOMED update.
</p>
</ul>
<p>
<li><strong>CIM10:</strong></li>
</p>
<ul>
<p>
Existing mappings will be propagated following the SNOMED update.
</p>
</ul>
</ul>
<p>
<h3><strong>Source vocabularies</strong></h3>
</p>
<p>
Mapping of the following source vocabularies will be updated:
</p>
<ul>

<li>CIEL</li>

<li>ICD9Proc</li>

<li>MeSH</li>

<li>OPCS4</li>

<li>UK Biobank</li>

<li>CDISC</li>

<li>CO-CONNECT TWINS</li>

<li>GRR</li>

<li>OMOP Invest Drugs</li>

<li>SNOMED Veterinary</li>

<li>AMT</li>

<li>HemOnc</li>

<li>ICDO3</li>

<li>LPD_Australia</li>

<li>SUS</li>

<li>Read</li>
</ul>
<p>
All vocabularies will include mapping improvements.
</p>

<strong><h2>Community Contribution</h2></strong>

<p>
In Aug 2025, we expect the following Contributions to be implemented:
</p>
<ul>
<li><strong><em>dm+d update by Dani Prieto Alhambra, University of Oxford and Erasmus MC, and SciForce team</em></strong></li>
Extensive refactoring of the machinery and the first vocabulary update since May 2023.
<li><strong><em>SINGAPORE COHORTS source vocabulary introduction by the team of Nanyang Technological University in association with Esmond Urwin and Phil Quinlan, University of Nottingham</em></strong></li>

</details>

<h1><strong>2025 February Release</strong></h1>

<p>
Two major changes are expected in this release: 
</p>


1. First, according to the <a href="https://forums.ohdsi.org/t/vocab-wg-oct-29-meeting-labs-and-conditions-postcoordination/22619/3">Committee</a> decision, concepts representing evaluation findings (e.g. Neutropenia or Elevated PSA) have been reconsidered: </li>
<ul>
<li>All pre-coordinated SNOMED concepts falling into the hierarchy of Evaluation Findings will undergo a revision of their Domain assignment as either Condition or Measurement.</li>

<li>The source concepts mapped to pre-coordinated SNOMED Condition concepts will assume the same Domain as per mapping rules.</li>

<li>The source concepts that have equivalent pre-coordinated SNOMED Measurement concepts (carrying the semantics of both lab test and its result ) will be mapped to these and assume the same Domain as per mapping rules.</li>

<li>In cases, when there are no pre-coordinated SNOMED Measurement concepts, the source concepts will be mapped to post-coordinated SNOMED Measurement (analyte) concepts and adequate value concepts (the result).</li>
</ul>

2. After extensive discussion, the Committee came up with the decision to roll back the mapping of CPT4 and HCPCS procedure codes to the Visit domain. These concepts are standard and belong to the Procedure or Observation domain according to their semantics. A new relationship is implemented to link CPT4 and HCPCS concepts to the Visit domain. Therefore, it will still be possible to use relationships to Visits, but with the help of a different relationship_id (Has asso visit).</li>


## 1. New Content Addition
<h3><strong>New Vocabulary(ies)</strong></h3>


<h4>
    <strong>EORTC QLQ</strong></h4>


<p>
In partnership with the European Organisation for Research and Treatment of Cancer (EORTC), we introduce new vocabulary to support source-level analytics coming from EORTC Quality of life surveys. The content was sourced from the EORTC QLQ via the Item Library Website and was limited to clinically validated items.
</p>
<ul>

<li>Concepts’ level overview:</li> 
<ul>
 
<li>Source and Transformation: Names come directly from the source. Concept Codes are made up of multiple components, including the item library id, the acronym of the concept class, and the entity's position within its specific concept class.</li>
 
<li>New concept_class_id’s, specific for EORTC QLQ instrumentary, such as EORTC QLQ C30, and disease-specific modules(e.g. EORTC QLQ CR29). They are added to the Measurement, Observation, and Meas Value domains.</li>
 
<li>Most of the concepts are non-standard, and classificational entries serving as intra-vocabulary groupers are added as exceptions for Time, Symptom, and Response Scales as well as for Questions to ease the navigation within terminology.</li> 
</ul>

<li>Relationships‘ level overview:</li> 
<ul>
 
<li>Structured relationships within the vocabulary include hierarchical and associative types, e.g. “Is a/Subsumes” and “Scale of/Has Scale”.</li>
 
<li>There are no relationships to other vocabularies</li> 
</ul></li> 
</ul>
<h2><strong>2. Vocabularies version refresh</strong></h2>



<table>
  <tr>
   <td><strong>Vocabulary</strong>
   </td>
   <td><strong>Vocabulary Module</strong>
   </td>
   <td><strong>Version </strong>
   </td>
  </tr>
  <tr>
   <td>ATC 
   </td>
   <td>NA
   </td>
   <td>2024-12-27
   </td>
  </tr>
  <tr>
   <td>LOINC 
   </td>
   <td>NA
   </td>
   <td>2.78 Aug 2024
   </td>
  </tr>
  <tr>
   <td>SNOMED 
   </td>
   <td>SNOMED CT International
   </td>
   <td>2024-08-01
   </td>
  </tr>
  <tr>
   <td>SNOMED 
   </td>
   <td>SNOMED CT US Edition
   </td>
   <td>2024-09-01
   </td>
  </tr>
  <tr>
   <td>SNOMED 
   </td>
   <td>SNOMED CT UK Edition
   </td>
   <td>2024-10-01
   </td>
  </tr>
  <tr>
   <td>MedDRA 
   </td>
   <td>NA
   </td>
   <td>2024-12-19
   </td>
  </tr>
  <tr>
   <td>HCPCS 
   </td>
   <td>NA
   </td>
   <td>January 2025 
   </td>
  </tr>
  <tr>
   <td>CPT4 
   </td>
   <td>NA
   </td>
   <td>2024AB UMLS
   </td>
  </tr>
  <tr>
   <td>ICD10PCS
   </td>
   <td>NA
   </td>
   <td>2025 
   </td>
  </tr>
  <tr>
   <td>CVX
   </td>
   <td>NA
   </td>
   <td>2024-09-05
   </td>
  </tr>
  <tr>
   <td>RxNorm
   </td>
   <td>NA
   </td>
   <td>2024-12-02
   </td>
  </tr>
  <tr>
   <td>SNOMED Veterinary
   </td>
   <td>NA
   </td>
   <td>2025-01-01
   </td>
  </tr>
</table>


<h2><strong>3. Concept-level changes overview</strong></h2>
<details>
<summary>Click here to expand</summary>

<h3><strong>3.1. Lifecycle attributes changes</strong></h3>


<ul>

<li>Six <strong>HCPCS </strong>codes (G9247, G2077, G9246, G2076, M1259, M1260) significantly changed their source long descriptions and are considered <strong><em>reused.</em></strong></li>
</ul>
<p>
NB! According to our current policy, we do not update the names of the reused codes. The whole list can be found on the <a href="https://github.com/OHDSI/Vocabulary-v5.0/wiki/Known-Issues-in-Vocabularies">Known Issues</a> page.
</p>
<p>

### <strong>3.2. Concept names</strong>
</p>
<ul>

<li>One <strong>NUCC </strong>concept <em>246Q00000X </em>was assigned with the source-asserted name: <em>‘Pathology Specialist/Technologist’</em> instead of<em> ‘Pathology Technician’</em></li>

<li>One <strong>UCUM </strong>concept name was corrected: <em>ml/cm [H2O], milliliter per centimeter of water</em></ul>

<h3><strong>3.3. Domain changes</strong></h3>

</li> 
<ul>
 
<li>Domain assignment of <strong>SNOMED</strong> concepts related to ‘Evaluation Findings’ has been revised. These concepts have been assigned with the Condition or Measurement domain as per the <a href="https://forums.ohdsi.org/t/vocab-wg-oct-29-meeting-labs-and-conditions-postcoordination/22619/3">Committee's</a> decision.</ul>
<p>

### <strong>3.4. Synonym changes</strong>
</p></li> 
</ul>

<li>The <strong>LOINC Consumer Name</strong> file has been added and implemented in the concept_synonym table. Please find more details in the vocabulary-centric version.</li>

<li><strong>SNOMED </strong>concept synonyms in <strong>Spanish </strong>have been implemented.</li>
</ul>
</details>
<h2><strong>4. Relationship-level changes overview</strong></h2>
<details>
<summary>Click here to expand</summary>
<p>

### <strong>4.1. Vertical (hierarchical) relationships:</strong>
</p>
<ul>

<li><strong><em>CPT4 - SNOMED</em></strong> hierarchy has been expanded. We embedded more than 2k CPT4 codes into the SNOMED hierarchy. <br>‘CPT4 - SNOMED cat’ relationships will continue to contribute to the hierarchy. After extensive testing, we concluded that their exclusion from the hierarchy leaves many standard procedure codes outside the concepts_ancestor. </li>

<li><strong><em>ICD10PCS - SNOMED</em> </strong>hierarchy has been improved in its preciseness. More than 8k erroneous ‘Is a’ links have been deprecated.</li>

<li><strong><em>LOINC-SNOMED hierarchy </em></strong>has been expanded.</li>
</ul>
<p>

### <strong>4.2. Horizontal (non-hierarchical/ mappings) relationships:</strong>
</p>
<ul>

<li><strong><em>SNOMED</em></strong>:</li>

Mapping of SNOMED concepts representing ‘Evaluation Findings’ to post-coordinated measurement and value pairs has been deprecated.</li>

<li><strong><em>HCPCS and CPT4:</em></strong></li>

Mapping of HCPCS and CPT4 concepts to the Visit domain has been deprecated. Instead, we introduce a new relationship ‘Has associated visit’ (relationship_id = ‘Has asso visit’) to link concepts with the semantics of visit, and the corresponding concepts in the Visit domain/ ETL may use these relationships if transformation logic requires such precision to create visits from procedure codes.</li>

<li><strong><em>ICD Family of vocabularies</em></strong> (ICD10, ICD10CM, ICD9CM, ICD10GM, ICD10CN, CIM10, and KCD7<strong>: </strong>existing mappings have been updated either due to community contribution or following the SNOMED update.</li>

<li><strong><em>Other vocabularies (CC)</em></strong>: new mapping has been added as a part of the Community Contribution Initiative for ICD10PCS.</li>
</ul>
</details>
<p>
<h3> For more advanced users, we have created a more detailed, vocabulary-focused version of the upcoming changes. Please find it below:</h3>
<details>
<summary>Click here to expand</summary>
<h1><strong>Feb 2025 release. Vocabulary-centric version</strong></h1>

<h3><strong>ATC</strong></h3>
<p>
<ul>
<li>The ATC vocabulary has been updated to the December 2024 version.
</p>

<li>New Additions: 92 new ATC codes have been added.</li>

<li>We continue refining the drugs with multiple ATC codes. We reviewed all RxNorm/RxNorm Extension concepts associated with five or more ATC codes. Unnecessary and redundant mappings were removed, resulting in cleaner ATC - RxNorm relationships. </li>

<li>All multivitamin preparations and combinations of different amino acids for parenteral nutrition were remapped to A11AA03 and B05BA10, respectively.</li>

<li>New QA: Additional validation checks were implemented based on information retrieved from the UMLS API. We use ATC codes assigned by UMLS to check a drug's corresponding 4th level of ATC. In case of a mismatch, concepts are subjected to review.</li></ul>
<p>
<h3><strong>CVX</strong></h3>
<p>
<ul>
<li>CVX vocabulary has been updated with its CVX 20240905 version.</li> 

<li>6 new concepts have been added.</li>
</ul>
<p>
<h3><strong>CPT4</strong></h3>
<p>
<ul>
<li>CPT4 has been updated to the 2024AB UMLS version.</li>

<li>27 historical CPT4 concepts have been added following the <a href="https://github.com/OHDSI/Vocabulary-v5.0/issues/75">Community request</a>.</li>

<li>One immunization code for the Chikungunya virus vaccine (90593) has been added but remains unmapped due to the absence of a proper CVX or RxNorm target.</li>

<li>Mapping to Visit rollback: CPT4 concepts, previously mapped to Visit concepts, are back to being Standard concepts in the Procedure or Observation domains. The rollback of mapping should simplify the usage of CPT4 and HCPCS concepts.</li>

<li>A new type of relationship has been created: ‘Has associated visit’ (relationship_id = ‘Has asso visit’) which connects CPT4 concepts with the semantics of visit and the corresponding concepts in the Visit domain:

<table>
  <tr>
   <td>
<strong>CPT4 concept</strong></li>
</ol>
   </td>
   <td><strong>standard_concept</strong>
   </td>
   <td><strong>relationship_id</strong>
   </td>
   <td><strong>Visit concept</strong>
   </td>
  </tr>
  <tr>
   <td>59850, Induced abortion, by 1 or more intra-amniotic injections (amniocentesis-injections), including hospital admission and visits, delivery of fetus and secundines
   </td>
   <td>S
   </td>
   <td>Has asso visit
   </td>
   <td>A0, Hospital
   </td>
  </tr>
  <tr>
   <td>99504, Home visit for mechanical ventilation care
   </td>
   <td>S
   </td>
   <td>Has asso visit
   </td>
   <td>OMOP4822459, Home Visit
   </td>
  </tr>
</table>


<p>
This relationship can be used to construct Visit records from CPT4 and HCPCS concepts.
</p></ul>
<p>
<h3><strong>HCPCS</strong></h3>
<p>
<ul>
<li>HCPCS has been updated to the January 2025 version.</li>

<li>Mapping to Visit rollback: HCPCS concepts, previously mapped to Visit concepts, are back to being Standard concepts in the Procedure or Observation domains. The rollback of mapping should simplify the usage of CPT4 and HCPCS concepts.</li>

<li>A new type of relationship has been created: ‘Has associated visit’ (relationship_id = ‘Has asso visit’) which connects HCPCS concepts with the semantics of visit and the corresponding concepts in the Visit domain:

<table>
  <tr>
   <td>
<strong>HCPCS concept</strong></li>
</ol>
   </td>
   <td><strong>standard_concept</strong>
   </td>
   <td><strong>relationship_id</strong>
   </td>
   <td><strong>Visit concept</strong>
   </td>
  </tr>
  <tr>
   <td>G9478, Services performed by other qualified therapist in the hospice setting, each 15 minutes
   </td>
   <td>S
   </td>
   <td>Has asso visit
   </td>
   <td>34, Hospice
   </td>
  </tr>
  <tr>
   <td>S9109, Congestive heart failure telemonitoring, equipment rental, including telescale, computer system and software, telephone connections, and maintenance, per month
   </td>
   <td>S
   </td>
   <td>Has asso visit
   </td>
   <td>OMOP5556618, Telehealth
   </td>
  </tr>
</table>


<p>

This relationship can be used to construct Visit records from CPT4 and HCPCS concepts.
</p>
</ul>
<p>
<h3><strong>ICD10PCS</strong></h3>
<p>
<ul>
<li>ICD10PCS has been updated to the 2025 version of the source.</li>

<li>Mappings of 22 ICD10PCS codes to Standard concepts in the Drug domain have been added. </li>

<li>8k imprecise ‘Is a’ relationships from ICD10PCD to SNOMED have been deprecated, resulting in a cleaner hierarchy in the Procedural domain.</li>
</ul>
<p>
<h3><strong>ICD Family</strong></h3>
<p>
We continue mapping harmonization across vocabularies by refactoring groups of concepts and adjusting grouping criteria in the Common Data Environment for the ICD family. Some previously integrated groups have been split to enhance the granularity of mappings.
ICD family has been affected by the post-coordination rollback. A group of concepts representing the evaluation findings (eg. E78.41, Elevated Lipoprotein(a)) has been remapped to pre-coordinated standard concepts in SNOMED.
<p>
<ul>
<li><strong>ICD10CM: </strong>
Existing mappings have been updated following:</li>
<ol>
<li>SNOMED update</li>
<li>Community contribution integration</li>
</ol>
<p>
<li><strong>ICD10: </strong>
Existing mappings have been updated following the SNOMED update.
</p></li>
<p>
<li><strong>ICD9CM:</strong>
Existing mappings have been updated following the:
</li>   
<ol>
<li>SNOMED update</li>
<li>Community contribution integration</li>   
</ol>
<p>
<li><strong>ICD10GM:</strong>
Existing mappings have been updated following the SNOMED update.</li>
</p>
<li><strong>ICD10CN:</strong>
Existing mappings have been updated following the SNOMED update.</li>
</p>
<p>
<li><strong>KCD7:</strong>
Existing mappings have been updated following the SNOMED update.</li>
</p>
<p>
<li><strong>CIM10:</strong>
Existing mappings have been updated following the SNOMED update.</li>
</p>
</ul>
<p>
<h3><strong>LOINC</strong></h3>
<p>
<ul>
<li>LOINC vocabulary has been updated with its 2.78 Aug 2024 version.</li>

<li>We continue the expansion of the LOINC - SNOMED hierarchy. In this release, we added more links between LOINC and SNOMED in the Lab tests area.</li>

<li>The LOINC Consumer Name file has been utilized in the concept_synonym table. As a result, common synonyms for the LOINC Lab tests are available in the concept_synonym table:</li>


<table>
  <tr>
   <td><strong>concept code</strong>
   </td>
   <td><strong>concept name</strong>
   </td>
   <td><strong>concept synonym</strong>
   </td>
  </tr>
  <tr>
   <td>32318-8
   </td>
   <td>Glucose [Moles/volume] in Specimen
   </td>
   <td>Glucose, Specimen
   </td>
  </tr>
  <tr>
   <td>5183-9
   </td>
   <td>Hepatitis A virus Ab [Units/volume] in Serum or Plasma by Immunoassay
   </td>
   <td>Hepatitis A virus (HAV) antibody, Blood
   </td>
  </tr>
</table>
</ul>

<p>
<h3><strong>MedDRA</strong></h3>
<p>
<ul>
<li>MedDRA has been updated according to the source version 27.1, effective September 2024.</li>

<li>The MedDRA-SNOMED / OMOP Extension hierarchy has been expanded.</li>

<li>A total of 1050 PT concepts and 12 LLTs have been mapped to concepts in standard vocabularies, primarily SNOMED.</li>

<li>MedDRA has been almost unaffected by the rollback of postcoordination. The reason is a clear distinction between the precoordinated Measurement results (eg. 10005760, Blood pressure systolic increased) and Conditions (eg. 10027905, Monocytopenia) in the vocabulary.</li>

<li>About 300 previously existing MedDRA-SNOMED mappings were manually reviewed to select the best mapping candidate, considering new suggested candidates from various sources, particularly UMLS, and the deprecation of some old concepts. </li>

</ul>
<p>
<h3><strong>SNOMED</strong></h3>
<p>
<ul>
<li>SNOMED has been updated according to the following versions of its modules:</li> 
<ul>
 
<li>2024-08-01 SNOMED CT International;</li>
 
<li>2024-09-01 SNOMED CT US Edition;</li>
 
<li>2024-10-01 SNOMED CT UK Edition.</li> 
</ul>

<li>Following the <a href="https://forums.ohdsi.org/t/vocab-wg-oct-29-meeting-labs-and-conditions-postcoordination/22619/3">Committee’s resolution</a>, we extensively reviewed concepts representing Evaluation Findings. These concepts became standard and, depending on their semantics, were assigned the condition or measurement domain. </li>

<li>Mapping of SNOMED Evaluation Findings to the respective measurements and their values has been deprecated.</li>

<li>Concept synonyms in Spanish have been introduced per the Community request.</li></ul>
<p>
<h3><strong>Read</strong></h3>
<p>
<ul>
<li>Minor changes related to mapping improvement have been performed.</li>

</ul>
<p>
<li><strong>RxNorm/RxNorm Extension</strong></li>
<p>
<ul>
<li>The vocabularies have been updated to the December 2024 version.</li>
</ul>
<p>
<h3><strong>NDC/SPL</strong></h3>
<p>
<ul>
<li>The vocabulary has been updated to the February 2024 version.</li>
</ul>
<p>
<h3><strong>UCUM</strong></h3>
<p>
<ul>
<li>One concept has been added as per the Community’s request: <em>{RU}/mL, relative units per milliliter</em></li>

<li>One concept name has been corrected: <em>ml/cm [H2O], milliliter per centimeter of water</em></li>
</ul>
<p>
<h3><strong>Source Vocabularies</strong></h3>
<p>
The following source vocabularies have been updated:
</p><ul>

<li>CIEL</li>

<li>ICD9Proc</li>

<li>MeSH</li>

<li>OPCS4</li>

<li>UK Biobank</li>

<li>CDISC</li>

<li>EDI</li>

<li>CO-CONNECT TWINS</li>

<li>GRR</li>

<li>OMOP Invest Drugs</li>
</ul>
<p>
All vocabularies have included mapping improvements.
</p>
<h3><strong>Community Contributions</strong></h3>
</p>
<ul>
<li><strong><em>Hierarchy of Routes by Theresa Burkard</em></strong>
<p>
Two new concepts for the Implant and Injectable routes have been added to the OMOP Extension. The relationship<em> ‘Has route of administration’</em> was leveraged to link Dose Forms to the Route concepts. These changes allow simplified calculation of DDD, based on the use of route information in the data.
</p></li>
<p>
<li><strong><em>HemOnc update by Robert Miller, Jeremy Warner, and Alexander Davydov</em></strong>
<p>
The HemOnc vocabulary has been updated according to the source version of 2024-12-19. The release adds approximately 3500 new Regimens, 750 new Regimen classes, and more than 200k new relationships.
</p></li>
<p>
<li><strong><em>SNOMED Veterinary update by Julie Green</em></strong>
<p>
SNOMED Veterinary has been updated according to the source version of 2025-01-01. This is the first update of Veterinary SNOMED since 2019!
</p></li>
<p>
<li><strong><em>ICD Family of vocabularies</em></strong> (ICD10, ICD10CM, ICD9CM, ICD10GM, ICD10CN, CIM10, and KCD7<strong>: </strong>existing mappings have been updated due to Community Contribution.</li>
<p>
<li><strong><em>Other vocabularies</em></strong>: new mapping has been added as a part of the Community Contribution Initiative for ICD10PCS.</li></ul>
<p></ul>
<h3><strong>Metadata</strong></h3>
<p>
In this release, we have renamed relationship_id predicate values in the relationship metadata table to correspond with the SSSOM format and the output of USAGI:
<table>
  <tr>
   <td>
<strong>Previous relationship_id predicate value</strong>
</p></li>
</ol>
   </td>
   <td><strong>New relationship_id predicate value</strong>
</p>
   </td>
  </tr>
  <tr>
   <td>eq - equivalent
</p>
   </td>
   <td>[exactMatch]
</p>
   </td>
  </tr>
  <tr>
   <td>up - uphill
</p>
   </td>
   <td>[broadMatch]
</p>
   </td>
  </tr>
  <tr>
   <td>down - downhill
</p>
   </td>
   <td>[narrowMatch]
</p>
   </td>
  </tr>
</table>
</ol>
</p>
</details>
<h1><strong>2024 August Release</strong></h1>

<h2><strong>1. OMOP Structural changes overview</strong></h2>
<h3><strong>Vocabulary modeling overview</strong></h3>
<p>
<strong>Pre-/Post-coordination migration</strong>
</p>
<p>
According to the discussion around the post-coordination of pre-coordinated SNOMED measurements, the Vocabulary Team <strong>does not perform</strong> any further post-coordination work.
</p>
<h3><strong>Canonical vocabulary tables</strong></h3>
<p>
<em>Pack_content</em> table, unavailable in Athena, will be available via the <a href="https://github.com/OHDSI/Vocabulary-v5.0">Vocabulary-v5.0 github repository</a>.
</p>
<h3><strong>New tables</strong></h3>


<p>
We will deliver the SSSOM-compatible metadata for certain relationships. The metadata will mimic the one we collect during the community contribution process and will contain the following information:
</p>
<ul>

<li><strong>Relationship metadata</strong> 
<ul>
 
<li><strong>Relationship_id predicate</strong> (how precise the relationships are): equivalent [exactMatch], uphill [broadMatch], downhill [narrowMatch]
 
<li><strong>Mapping tool (</strong>name of the tool or approach used to derive mappings if any)
 
<li><strong>Mapping source</strong> (source of the mapping if  relationships are coming from the curated sources such as  UMLS)
 
<li><strong>Confidence </strong>(how confident human reviewer is about the quality of the mapping)
 
<li><strong>Mapper_id </strong>(identifier of the person who performed the mappings if any)
 
<li><strong>Reviewer_id </strong>(identifier of the person who reviewed the mappings if any)
</li> 
</ul>
</li> 
</ul>
<ul>

<li><strong>Concept metadata<br></strong>
<p>

    NB! The structure of basic vocabulary tables (i.e. concept,concept_relationship) will not be changed and the first release of metadata will be stored in separate tables.
</p>
</li>
</ul>
<h2><strong>2. New Content Addition</strong></h2>


<h3><strong>New Vocabulary(ies)</strong></h3>


<h4>
    <strong>СDISC</strong></h4>


<ul>

<li>In partnership with the Critical Path Institute, we introduce the CDISC (Clinical Data Interchange Standards Consortium) - a cornerstone terminology used in SDTM (data model for clinical trial data). We used 2023_11 version.

<li>Concepts’ level overview: 
<ul>
 
<li>We used NCI-metathesaurus as the source. We included the full list of CDISC values available.
 
<li>In some cases concept codes are represented as a complex construct from a unique source identifier and CDISC code values (where available) separated by ‘-’. 
 
<li>The vocabulary is enriched with synonyms to facilitate the ETL process. 
 
<li>All the CDISC concepts are non-standard.
</li> 
</ul>

<li>Relationships‘ level overview: 
<ul>
 
<li>Mappings are limited to those that can be either algorithmically derived from NCI-metathesaurus tables for clear 1:1 mappings, or curated manually for pre-selected, prioritized ones. 
</li> 
</ul>
</li> 
</ul>
<h3><strong>Vocabularies version refresh</strong></h3>



<table>
  <tr>
   <td><strong>Vocabulary</strong>
   </td>
   <td><strong>Vocabulary Module</strong>
   </td>
   <td><strong>Version </strong>
   </td>
  </tr>
  <tr>
   <td>ATC 
   </td>
   <td>NA
   </td>
   <td> January 2024 version
   </td>
  </tr>
  <tr>
   <td>LOINC 
   </td>
   <td>NA
   </td>
   <td> 2.77 Feb 2024 version
   </td>
  </tr>
  <tr>
   <td>SNOMED 
   </td>
   <td>SNOMED CT International
   </td>
   <td>2024-02-01
   </td>
  </tr>
  <tr>
   <td>SNOMED 
   </td>
   <td>SNOMED CT US Edition
   </td>
   <td>2024-03-01
   </td>
  </tr>
  <tr>
   <td>SNOMED 
   </td>
   <td>SNOMED CT UK Edition
   </td>
   <td>2024-04-10
   </td>
  </tr>
  <tr>
   <td>MedDRA 
   </td>
   <td>NA
   </td>
   <td>version 27.0, effective from March 2024
   </td>
  </tr>
  <tr>
   <td>HCPCS 
   </td>
   <td>NA
   </td>
   <td>July 2024
   </td>
  </tr>
  <tr>
   <td>CPT4 
   </td>
   <td>NA
   </td>
   <td>2024AA 
   </td>
  </tr>
  <tr>
   <td>CMS Place of Service vocabulary
   </td>
   <td>NA
   </td>
   <td>May 2, 2024
   </td>
  </tr>
  <tr>
   <td>ICD10CM 
   </td>
   <td>NA
   </td>
   <td>FY2025, effective from October 01, 2024
   </td>
  </tr>
  <tr>
   <td>EDI
   </td>
   <td>NA
   </td>
   <td>July 2024 version
   </td>
  </tr>
  <tr>
   <td>Visit 
   </td>
   <td>NA
   </td>
   <td>August 2024
   </td>
  </tr>
  <tr>
   <td>OMOP Extension
   </td>
   <td>NA
   </td>
   <td>August 2024
   </td>
  </tr>
</table>

<h2><strong>3. Concept-level changes overview</strong></h2>
<details>
<summary>Click here to expand</summary>


<h3>
    <strong>Lifecycle attributes changes:</strong></h3>


<ul>

<li><strong><em>HCPCS</em></strong>: 
<ul>
 
<li>We improved the precision of validity dates of reused codes to ensure more accurate cohort building.
</li> 
</ul>

<li><strong><em>CMS Place of Service</em></strong>: 
<ul>
 
<li>Concept <em>‘27, Inpatient Long-term Care (Deprecated)’</em> has been deprecated by the source and its concept code was <strong>reused</strong>. 
</li> 
</ul>
</li> 
</ul>
<p>
NB! According to our current policy, we do not update the names of the reused codes.
</p>
<h3><strong>Name changes</strong></h3>


<ul>

<li><strong><em>ATC</em></strong>: 
<ul>
 
<li>We corrected the names of ATC classes based on the refined assignment of routes of administration. 
</li> 
</ul>

<li><strong><em>CMS Place of Service</em></strong>: 
<ul>
 
<li>We added a note ‘(Deprecated)’ to the names of the codes deprecated by the source concepts. These codes are maintained as Standard (unless they are mapped). 
</li> 
</ul>

<li><strong><em>PPI</em></strong>: 
<ul>
 
<li>Concept name has been changed for some concepts as a part of the Community Contribution Initiative.
</ul>
</ul>
<h3><strong>Domain changes</strong></h3>


<ul>

<li><strong><em>SNOMED</em></strong>: 
<ul>

<li>Concepts related to ‘Allergic reactions’ have been moved to the Condition domain.
 
<li>Concepts related to ‘Patient encounters’ have been moved to the Observation domain.
</ul>
</ul>
<h3><strong>Class changes</strong></h3>


<ul>

<li><strong><em>PPI</em></strong>: 
<ul>
 
<li>Concept class has been changed for some concepts as a part of the Community Contribution Initiative.
</li> 

</li> 
</li> 
</li> 
</ul>
</li> 

</li> 
</ul>
</details>

<h2><strong>4. Relationship-level changes overview</strong></h2>
<details>
<summary>Click here to expand</summary>

<p>
<strong>Vertical (hierarchical) relationships:</strong>
</p>
<ul>

<li><strong><em>LOINC - SNOMED</em></strong> hierarchy has been expanded.

<li><strong><em>MedDRA - SNOMED / OMOP Extension</em></strong> hierarchy has been expanded.

<li><strong><em>CPT4 - SNOMED</em></strong> hierarchy has been expanded. We embedded CPT4 anesthesia-related codes into the SNOMED hierarchy. <br>CPT4 - SNOMED cat’ relationships will continue to contribute to the hierarchy. After extensive testing, we concluded that their exclusion from the hierarchy leaves a large number of standard procedure codes outside the concepts_ancestor. 

<li><strong><em>ATC-RxNorm Relationships</em></strong> hierarchy has been expanded and refined. We introduced a new source-based approach to derive relationships from existing drug vocabularies and greatly refined the relationships to improve accuracy and comprehensiveness. We constructed new relationships for the ATC codes introduced since the previous release. We cleaned up old relationships from ATC to RxNorm drugs.
</li>
</ul>
<p>
<strong>Horizontal (non-hierarchical/ mappings) relationships:</strong>
</p>
<ul>

<li><strong><em>SNOMED</em></strong>:

<ul><li>SNOMED concepts in the Measurement domain mapped to LOINC during the previous release have become standard and their mappings to LOINC have been reverted. LOINC - SNOMED deduplication to be discussed in future Vocabulary WG sessions.

<li>Some of the SNOMED concepts were mapped over to their standard counterparts. 
</ul>
<p>

It includes both cases when SNOMED concepts were standard and cases when SNOMED concepts did not have mappings. Currently, these affect the following chapters:
</p> 
<ul>
 
<ul><li>Vaccine and immunization codes in the procedure domain
 
<li>Units, providers and drugs
 
<li>Personal history and allergies
 
<li>Geography
</ul>
</li> 
</ul>

<li><strong><em>MedDRA</em></strong>: new mappings for PT/LLT terms have been added.

<li><strong><em>ATC</em></strong>: old mappings from ATC to RxNorm ingredients have been cleaned up.

<li><strong><em>HCPCS:</em></strong> drug mapping has been improved (incl. those processed as a part of Community Contribution Initiative).

<li><strong><em>CPT4: </em></strong>newly added immunization codes <em>90624</em> and <em>90695</em> have been mapped to Standard concepts in the Drug domain.

<li><strong><em>Read: </em></strong>missing ‘Maps to value’ relationships have been added (bugfix).

<li><strong><em>CMS Place of Service </em></strong> 
<ul>
 
Concepts <em>‘02, Telehealth Provided Other than in Patient’s Home’</em> and <em>‘10, Telehealth Provided in Patient’s Home’</em> have been destandardized and mapped to the Standard Telehealth concept in the Visit vocabulary, as well as other concepts, previously mapped to <em>‘02, Telehealth Provided Other than in Patient’s Home’</em> and <em>‘10, Telehealth Provided in Patient’s Home’</em>
</li> 
</ul>

<li><strong><em>ICD Family of vocabularies</em></strong> (ICD10, ICD10CM, ICD9CM, ICD10GM, ICD10CN, CIM10 and KCD7<strong>: </strong>existing mappings have been updated either due to community contribution or following the SNOMED update.

<li><strong><em>EDI</em></strong>: new mappings have been added as a part of the Community Contribution Initiative.

<li><strong><em>Other vocabularies (CC)</em></strong>: new mappings have been added as a part of the Community Contribution Initiative for ICD10PCS.

</ul>
</details>
<p>
<p>
<p>
<h3><strong>For more advanced users, we have created a more detailed, vocabulary-focused version of the upcoming changes. Please find it below:</strong></h3>
<details>
<h2><strong>2024 August Release. Vocabulary-centric version</strong></h2>
<summary>Click here to expand</summary>

<h2><strong>1. Structural changes</strong></h2>

<ul>
    <li><em>Pack_content</em> table, unavailable from the Athena, will be available via the <a href="https://github.com/OHDSI/Vocabulary-v5.0">Vocabulary-v5.0 GitHub repository</a>.</li>
    <li>We will deliver the SSSOM-compatible metadata for certain relationships. The metadata will mimic the one we collect during the community contribution process and will contain the following information:
        <ul>
            <li><strong>Relationship metadata</strong>
                <ul>
                    <li><strong>Relationship_id predicate</strong> (how precise the relationships are): equivalent [exactMatch], uphill [broadMatch], downhill [narrowMatch]</li>
                    <li><strong>Mapping tool</strong> (name of the tool or approach used to derive mappings if any)</li>
                    <li><strong>Mapping source</strong> (source of the mapping if relationships are coming from curated sources such as UMLS)</li>
                    <li><strong>Confidence</strong> (how confident a human reviewer is about the quality of the mapping)</li>
                    <li><strong>Mapper_id</strong> (identifier of the person who performed the mappings if any)</li>
                    <li><strong>Reviewer_id</strong> (identifier of the person who reviewed the mappings if any)</li>
                </ul>
            </li>
        </ul>
    </li>
    <li><strong>Concept metadata</strong><br>
        NB! The structure of basic vocabulary tables (i.e. concept, concept_relationship) will not be changed, and the first release of metadata will be stored in separate tables.
    </li>
</ul>

<h2><strong>2. ATC</strong></h2>

<ul>
    <li>ATC has been refreshed to the most recent January 2024 version.</li>
    <li>Concepts’ level overview:
        <ul>
            <li>We corrected the names of ATC classes based on the refined assignment of routes of administration.</li>
        </ul>
    </li>
    <li>Relationships’ level overview:
        <ul>
            <li>We introduced a new source-based approach to derive relationships from existing drug vocabularies and greatly refined the relationships to improve accuracy and comprehensiveness.</li>
            <li>We constructed new relationships for the ATC codes introduced since the previous release.</li>
            <li>We cleaned up old relationships from ATC to RxNorm drugs and ingredients.</li>
        </ul>
    </li>
</ul>


<h2><strong>3. LOINC</strong></h2>


<ul>

<li>LOINC vocabulary has been updated with its 2.77 Feb 2024 version.

<li>Relationships’ level overview: 
<ul>
 
<li>The LOINC-SNOMED hierarchy has been expanded.
 
<li>SNOMED concepts in the Measurement domain mapped to LOINC during the previous release have become standard and their mappings to LOINC have been reverted. LOINC - SNOMED deduplication to be discussed in future Vocabulary WG sessions.
</li> 
</ul>
</li> 
</ul>
<h2><strong>4. SNOMED package</strong></h2>

<ul>
    <li>SNOMED has been updated according to the following versions of its modules:
        <ul>
            <li>2024-02-01 SNOMED CT International;</li>
            <li>2024-03-01 SNOMED CT US Edition;</li>
            <li>2024-04-10 SNOMED CT UK Edition.</li>
        </ul>
    </li>
    <li>Concepts’ level overview:
        <ul>
            <li>Allergic reactions have been moved to the Condition domain.</li>
            <li>Patient encounters have been moved to the Observation domain.</li>
        </ul>
    </li>
    <li>Relationships’ level overview:
        <ul>
            <li>SNOMED concepts in the Measurement domain mapped to LOINC during the previous release have become standard and their mappings to LOINC have been reverted. LOINC - SNOMED deduplication to be discussed in future Vocabulary WG sessions.</li>
            <li>Some of the SNOMED concepts were mapped over to their standard counterparts.</li>
        </ul>
    </li>
    <p>It includes both cases when SNOMED concepts were standard and cases when SNOMED concepts did not have mappings. Currently, these affect the following chapters:</p>
    <ul>
        <li>Vaccine and immunization codes in the procedure domain</li>
        <li>Units, providers and drugs</li>
        <li>Personal history and allergies</li>
        <li>Geography</li>
    </ul>
    <li>According to the discussion around the post-coordination of pre-coordinated SNOMED measurements, we <strong>do not perform</strong> any further post-coordination.</li>
</ul>

<h2><strong>5. MedDRA</strong></h2>

<ul>
    <li>MedDRA has been updated according to the source version 27.0, effective from March 2024.</li>
    <li>Relationships’ level overview:
        <ul>
            <li>The MedDRA-SNOMED / OMOP Extension hierarchy has been expanded.</li>
            <li>Hierarchy mirroring (bugfix):
                <ul>
                    <li>Pre-coordinated MedDRA terms (Measurements) are currently positioned below general SNOMED in affected cases.</li>
                </ul>
            </li>
        </ul>
    </li>
</ul>
<h2><strong>6. HCPCS</strong></h2>


<ul>

<li>HCPCS has been updated according to the July 2024 version.

<li>Concepts’ level overview: 
<ul>
 
<li>We improved the precision of validity dates of reused codes to ensure more accurate cohort building.
</li> 
</ul>

<li>Relationships’ level overview: 
<ul>
 
<li>We improved drug mapping (incl. community contribution).
</li> 
</ul>
</li> 
</ul>
<h2><strong>7. CPT4</strong></h2>


<ul>

<li>CPT4 has been updated according to the 2024AA version of UMLS Metathesaurus.

<li>Relationships’ level overview: 
<ul>
 
<li>Newly added immunization codes <em>90624</em> and <em>90695</em> have been mapped to Standard concepts in the Drug domain.
 
<li>We expanded the CPT4 - SNOMED hierarchy by embedding CPT4 anesthesia-related codes into the SNOMED hierarchy. 
 
<li>‘CPT4 - SNOMED cat’ relationships will continue to contribute to the hierarchy. After extensive testing, we concluded that their exclusion from the hierarchy leaves a large number of standard procedure codes outside the concepts_ancestor. 
</li> 
</ul>
</li> 
</ul>
<h2><strong>8. CMS Place of Service</strong></h2>


<ul>

<li>CMS Place of Service vocabulary has been updated according to the May 2, 2024 version.

<li>Concepts’ level overview: 
<ul>
 
<li>We added a note ‘(Deprecated)’ to the names of the codes deprecated by the source concepts. These codes are maintained as Standard (unless they are mapped). 
 
<li>Concept <em>‘27, Inpatient Long-term Care (Deprecated)’</em> has been deprecated by the source and its concept code was <strong>reused</strong>. According to our current policy, we do not update the names of the reused codes.
</li> 
</ul>

<li>Relationships’ level overview: 
<ul>
 
<li>Concepts <em>‘02, Telehealth Provided Other than in Patient’s Home’</em> and <em>‘10, Telehealth Provided in Patient’s Home’</em> have been destandardized and mapped to the Standard Telehealth concept in the Visit vocabulary, as well as other concepts, previously mapped to <em>‘02, Telehealth Provided Other than in Patient’s Home’</em> and <em>‘10, Telehealth Provided in Patient’s Home’</em>
</li> 
</ul>
</li> 
</ul>
<h2><strong>9. Visit</strong></h2>


<ul>

<li>Concepts’ level overview: 
<ul>
 
<li>A new OMOP-created concept has been added to the Visit vocabulary: <em>OMOP5556618, Telehealth</em>. This concept is intended to be a standard concept for all Telehealth visits, with CMS Place of Service codes 02 and 10 mapped to it.
</li> 
</ul>
</li> 
</ul>
<h2><strong>10. Read</strong></h2>


<ul>

<li>Relationships’ level overview: 
<ul>
 
<li>Missing ‘Maps to value’ relationships have been added (bugfix)
</li> 
</ul>
</li> 
</ul>
<h2><strong>11. СDISC</strong></h2>


<ul>

<li>In partnership with the Critical Path Institute, we introduce the CDISC (Clinical Data Interchange Standards Consortium) - a cornerstone terminology used in SDTM (data model for clinical trial data). We used the 2023_11 version.

<li>Concepts’ level overview: 
<ul>
 
<li>We used NCI-metathesaurus as the source. We included the full list of CDISC values available.
 
<li>In some cases concept codes are represented as a complex construct from a unique source identifier and CDISC code values (where available) separated by ‘-’. 
 
<li>The vocabulary is enriched with synonyms to facilitate the ETL process. 
 
<li>All the CDISC concepts are non-standard.
</li> 
</ul>

<li>Relationships‘ level overview: 
<ul>
 
<li>Mappings are limited to those that can be either algorithmically derived from NCI-metathesaurus tables for clear 1:1 mappings, or curated manually for pre-selected, prioritized ones. 
</li> 
</ul>
</li> 
</ul>
<h2><strong>12. ICD Family</strong></h2>


<ul>

<li>Overview: 
<ul>
 
<li>In this release, we incorporate external mapping sources, such as SNOMED - ICD mappings and UMLS into the ICD Family Common Data Environment. 
 
<li>ICD10, ICD10CM, ICD9CM, ICD10GM, ICD10CN, CIM10 and KCD7 vocabularies have been updated to take into account new mapping candidates.
 
<li>With additional mapping sources integration, we continue mapping harmonization across vocabularies by refactoring groups of concepts and adjusting grouping criteria. Some previously integrated groups have been split to enhance the granularity of mappings.
</li> 
</ul>

<li><strong>ICD10CM: </strong> 
<ul>
 
<li>Has been updated to the latest version (FY2025), effective from October 01, 2024.
 
<li>Relationships’ level overview:  
<ul>
  
<li>Existing mappings have been updated following:   
<ul>
   
<li>SNOMED update
   
<li>Community contribution integration
</li>   
</ul>
</li>   
</ul>
</li>   
</ul>

<li><strong>ICD10: </strong> 
<ul>
 
<li>Relationships’ level overview:  
<ul>
  
<li>Existing mappings have been updated following the SNOMED update.
</li>  
</ul>
</li>  
</ul>

<li><strong>ICD9CM:</strong> 
<ul>
 
<li>Relationships’ level overview:  
<ul>
  
<li>Existing mappings have been updated following the:   
<ul>
   
<li>SNOMED update
   
<li>Community contribution integration
</li>   
</ul>
</li>   
</ul>
</li>   
</ul>

<li><strong>ICD10GM:</strong> 
<ul>
 
<li>Relationships’ level overview:  
<ul>
  
<li>Existing mappings have been updated following the SNOMED update.
</li>  
</ul>
</li>  
</ul>

<li><strong>ICD10CN:</strong> 
<ul>
 
<li>Relationships’ level overview:  
<ul>
  
<li>Existing mappings have been updated following the SNOMED update.
</li>  
</ul>
</li>  
</ul>

<li><strong>KCD7:</strong> 
<ul>
 
<li>Relationships’ level overview:  
<ul>
  
<li>Existing mappings have been updated following the SNOMED update.
</li>  
</ul>
</li>  
</ul>

<li><strong>CIM10:</strong> 
<ul>
 
<li>Relationships’ level overview:  
<ul>
  
<li>Existing mappings have been updated following the SNOMED update.
</li>  
</ul>
</li>  
</ul>
</li>  
</ul>
<h2><strong>13. Community contributions</strong></h2>


<ul>

<li><strong>PPI:</strong> 
<ul>
 
<li>Concepts’ level overview:  
<ul>
  
<li>Concept class and concept name have been changed for some concepts
</li>  
</ul>
</li>  
</ul>

<li><strong>HCPCS</strong> 
<ul>
 
<li>Relationships’ level overview:  
<ul>
  
<li>The mapping of one drug HCPCS code has been improved using the community contribution input.
</li>  
</ul>
</li>  
</ul>

<li><strong>ICD10PCS</strong> 
<ul>
 
<li>Relationships’ level overview:  
<ul>
  
<li>Mappings of some ICD10PCS codes to Standard concepts in the Drug domain have been added. 
</li>  
</ul>
</li>  
</ul>

<li><strong>ICD10CM</strong> 
<ul>
 
<li>Relationships’ level overview:  
<ul>
  
<li>Mappings have been improved with the help of the community contribution input.
</li>  
</ul>
</li>  
</ul>

<li><strong>ICD9CM</strong> 
<ul>
 
<li>Relationships’ level overview:  
<ul>
  
<li>Mappings have been improved with the help of the community contribution input.
</li>  
</ul>
</li>  
</ul>
</li>  
</ul>
<h2><strong>14. Community contributions: EDI</strong></h2>


<ul>

<li>EDI, the Korean Electronic Data Interchange code system was updated as a part of a community contribution initiative/pipeline.

<li>The vocabulary has been updated to the July 2024 version. 
<ul>
 
<li>Source data update was done by Seng Chan You and Yiju Park. 
 
<li>The resulting content was integrated by the vocabulary team using the stage table transfer approach.
</li> 
</ul>
</li> 
</ul>
</details>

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