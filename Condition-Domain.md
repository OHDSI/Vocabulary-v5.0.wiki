<h2><strong>Condition Domain</strong></h2>
<p>
Conditions are records of a Person suggesting the presence of a disease or medical condition stated as a diagnosis, a sign or a symptom, which is either observed by a Provider or reported by the patient. Note that the Condition Domain makes no distinction between a mere observation of a symptom, a fully worked out diagnosis or anything in between.
</p>
<p>
Condition domain Concepts should be used only in the condition_concept_id fields of the CONDITION_OCCURRENCE and CONDITION_ERA tables, as well as the value_as_concept_id field in the OBSERVATION table (for observations “History of”, “Family history of” etc.).
</p>
<h3><strong>Overall Structure</strong></h3>

![Structure of Condition Domain](https://github.com/user-attachments/assets/78605040-218c-468f-95fd-6ca5b9d16c87)

<p>
Structure of Condition Domain
</p>
<p>
Standard Concepts are taken from the <a href="https://github.com/OHDSI/Vocabulary-v5.0/wiki/Vocab.-SNOMED">SNOMED</a> vocabulary. All valid (invalid_reason is null) SNOMED Concepts of the Condition Domain are Standard Concepts and can therefore be used in the condition_concept_id in the CONDITION_OCCURRENCE and CONDITION_ERA tables.
</p>
<p>
SNOMED is a hierarchical vocabulary. Therefore SNOMED concepts can also be used as Class Concepts: descendants of any SNOMED Concept in the CONCEPT_ANCESTOR table can be expected to be a correct semantic match in a query.
</p>
<p>
MeDRA is used as an additional classification system. The connection between MedDRA and SNOMED is accomplished at the level of MedDRA Preferred Term Concept to the equivalent SNOMED concept. As a result, MedDRA Concepts can also be used to query data, where SNOMED descendants of any MedDRA Concept in the CONCEPT_ANCESTOR table can be expected to be a correct semantic match. However, MedDRA Low Level Term Concepts are not mapped to SNOMED. Also, due to this selective mapping, SNOMED Concepts that are more general than their MedDRA Preferred Term equivalent cannot be retrieved by a CONCEPT_ANCESTOR query.
</p>
<h3><strong>Relationships</strong></h3>


<p>
All Source Vocabularies are mapped to SNOMED Standard Concepts. The mapping is either provided by the vocabulary source (Read, CIEL, MeSH) or developed by the Vocabulary Team.
</p>
<h4><strong>ICD10 to SNOMED mapping</strong></h4>


<p>
A number of different sources (UMLS, NHS) were used as input for a mapping between ICD10CM and SNOMED, and then manually curated by the vocabulary team. Note that ICD10 contains predominantly Condition Concepts, but also Procedure, Observation, Device, Measurement or mixed Concepts. <strong>Note:</strong> Do not use this mapping for ICD10CM (US-Version) Concepts. ICD10 and ICD10CM concepts with the same concept_code may or may not have the same semantic definition.
</p>
<h4><strong>ICD10CM to SNOMED mapping</strong></h4>


<p>
A number of different sources (UMLS, NHS) were used as input for a mapping between ICD10CM and SNOMED, and then manually curated by the vocabulary team. Note that ICD10CM contains predominantly Condition Concepts, but also Procedure, Observation, Device, Measurement or mixed Concepts. <strong>Note:</strong> Do not use this mapping for ICD10 (WHO-Version) Concepts. ICD10 and ICD10CM concepts with the same concept_code may or may not have the same semantic definition.
</p>
<h4><strong>Read to SNOMED mapping</strong></h4>


<p>
The Read distribution contains a mapping to SNOMED. This mapping is used, and deprecated SNOMED target Concepts are replaced by their valid updates. Note: Many of the Read codes are mapped to SNOMED-UK Concepts if there is no appropriate Concept in SNOMED-Int or if they haven't been de-duplicated yet.
</p>
<h4><strong>OXMIS to SNOMED mapping</strong></h4>


<p>
This mapping was curated by the vocabulary team.
</p>
<h4><strong>CIEL to SNOMED mapping</strong></h4>


<p>
The CIEL distribution contains a mapping to SNOMED. This mapping is used, and deprecated SNOMED target Concepts are replaced by their valid updates.
</p>
<h4><strong>MeSH to SNOMED mapping</strong></h4>


<p>
The mapping from MeSH to SNOMED contained in the UMLS distribution was used.
</p>
<h4><strong>ICD9CM to SNOMED mapping</strong></h4>


<p>
A number of different sources (UMLS, HLI) were used as input for a mapping between ICD9CM and SNOMED, and then manually curated by the vocabulary team. Note that ICD9CM contains predominantly Condition Concepts, but also Procedure, Observation, Device, Measurement or mixed Concepts.
</p>
<h4><strong>ICD9CM to MedDRA mapping</strong></h4>


<p>
A number of different sources (UMLS, MSSO) were used as input for a mapping between ICD9CM and MedDRA, and then manually curated by the vocabulary team. <strong>Note:</strong> This mapping is provided for historical reasons and convenience, but does not participate in the hierarchical structure of the Condition Domain.
</p>
<h4><strong>Internal relationships</strong></h4>


<p>
All relationships provided by SNOMED and MedDRA are loaded, but renamed to follow the relationship_id formatting rules and allow for bi-directional mappings, see <a href="https://github.com/OHDSI/Vocabulary-v5.0/wiki/Vocab.-SNOMED">SNOMED</a> and <a href="https://github.com/OHDSI/Vocabulary-v5.0/wiki/Vocab.-MedDRA">MedDRA</a>.
</p>