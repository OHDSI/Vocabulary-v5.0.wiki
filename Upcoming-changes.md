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
We will deliver the SSSOM-compatible metadata for the certain relationships. The metadata will mimic the one we collect during the community contribution process and will contain the following information:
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

<details>
<summary><h3><strong>3. Concept-level changes overview</strong></h3></summary>
<h2><strong>3. Concept-level changes overview</strong></h2>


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
<details>
<summary><h3><strong>4. Relationship-level changes overview</strong></h3></summary>
<h2><strong>4. Relationship-level changes overview</strong></h2>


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
<h3><strong>For more sophisticated users we created a more detailed vocabulary-centric version of the upcoming changes. Please find it below:</strong></h3>
<details>
<summary><h3><strong>2024 August Release. Vocabulary-centric version</strong></h3></summary>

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