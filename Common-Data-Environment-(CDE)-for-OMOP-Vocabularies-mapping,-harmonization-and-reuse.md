<p>
<strong>Common Data Environment (CDE) for OMOP Vocabularies mapping, harmonization and reuse</strong>
</p>
<p>
Observational health data often contain similar information from various sources, such as controlled medical terminologies or free-text sources, leading to mapping discrepancies within OMOP vocabularies and across different datasets (Fig.1).
</p>
<p>

<img src="https://github.com/OHDSI/Vocabulary-v5.0/blob/Images/wiki_imgs/CDE/CDE_FIG1.png" width="" alt="alt_text" title="image_tooltip">

</p>
<p>
<strong>Fig. 1 – Example of mapping discrepancies between different ICD vocabularies</strong>
</p>
<p>
Curation of mappings can be a time-consuming task that requires expertise in both medical and terminology domains. By optimizing mapping strategies, efficiency and accuracy can be greatly improved.
</p>
<p>
The OHDSI Vocabulary team has been working on developing automated processes for updating mapping targets and creating a common data environment (CDE) for custom data sets. This project aims to further enhance our efforts by creating a universal CDE that can accommodate all types of source data.
</p>
<p>
The main focus is to create a framework for organizing various source data, storing mapping candidates from different sources, and facilitating decision-making on the best mappings to use. To address the indicated challenges, we have created the universal CDE and implemented it for the ICD family vocabularies refresh during the ICD overhaul (<a href="https://github.com/OHDSI/Vocabulary-v5.0/releases/tag/v20240229_1709217174.000000">February 2024 Vocabulary release</a> [2]) and <a href="https://github.com/OHDSI/Vocabulary-v5.0/releases">August 2024 release</a>. 
</p>
<p>
CDE is a universal way of data organization for vocabularies, groups of vocabularies (like ICD), and ETL data, irrespective of the origin. The CDE is used to create more precise and effective mappings by reusing existing mappings for close semantic matches and by effective detection and resolving mapping discrepancies (Fig.2).
</p>
<p>


<img src="https://github.com/OHDSI/Vocabulary-v5.0/blob/Images/wiki_imgs/CDE/CDE_Fig2.png" width="" alt="alt_text" title="image_tooltip">

</p>
<p>
<strong>Fig. 2 – The common data environment work- and data flow</strong>
</p>
<p>
The idea behind the CDE is to create groups of concepts that share semantic entities (clinical facts). Some of them are used to produce mappings, while others are used to support mapping control:
</p>
<ul>

<li>Strict group – concepts with the same or insignificantly different (according to OMOP use cases) meaning. This kind of group has a name that reflects the meaning of the group most precisely. This group name is used for mapping. 

<li>Medium group – concepts with close but not identical meanings. Medium groups are used to align mappings for the related concepts.

<li>Broad group – groups by other ways of grouping (e.g. hierarchical ICD categories or other classifications).
</li>
</ul>
<p>
The CDE contains concept codes and concept names, mapping with their sources and metadata. Mapping candidates originate from automated and manual mapping tables, automatic mapping replacements, external mapping sources, such as SNOMED to ICD10CM equivalence tables, and a community contribution. The format of metadata in CDE is SSSOM-compatible [3, 4] and includes predicate_id (‘Maps to equivalent’, ‘Maps to uphill’, ‘Maps to downhill’, etc.), mapping_tool and mapping_justification. The actual CDE structure is represented in Table 1.
</p>
<p>
<strong>Table 1. CDE structure</strong>
</p>

<table>
  <tr>
   <td><strong>Field name</strong>
   </td>
   <td><strong>Content</strong>
   </td>
  </tr>
  <tr>
   <td>concept_code
   </td>
   <td>source_code or its equivalent
   </td>
  </tr>
  <tr>
   <td>concept_name
   </td>
   <td>source_code_description or its equivalent
   </td>
  </tr>
  <tr>
   <td>hierarchy
   </td>
   <td>ancestors of the source concept, NULLable
   </td>
  </tr>
  <tr>
   <td>vocabulary_id
   </td>
   <td>source_vocabulary_id or its equivalent
   </td>
  </tr>
  <tr>
   <td>concept_class_id
   </td>
   <td>concept_class_id, NULLable
   </td>
  </tr>
  <tr>
   <td>domain_id
   </td>
   <td>domain_id, NULLable
   </td>
  </tr>
  <tr>
   <td>counts
   </td>
   <td>used only for custom data sets, NULLable
   </td>
  </tr>
  <tr>
   <td>group_id
   </td>
   <td>strict_group_id assigned during concepts semantic grouping
   </td>
  </tr>
  <tr>
   <td>group_name
   </td>
   <td>strict_group_name assigned during semantic grouping, which is used for mappings
   </td>
  </tr>
  <tr>
   <td>group_code
   </td>
   <td>vocabulary_id:source_code pairs array
   </td>
  </tr>
  <tr>
   <td>medium_group_id
   </td>
   <td>medium_group_id assigned during concept grouping
   </td>
  </tr>
  <tr>
   <td>broad_group_id
   </td>
   <td>broad_group_id assigned during concept grouping
   </td>
  </tr>
  <tr>
   <td>relationship_id
   </td>
   <td>relationship_id (‘Maps to’, ‘Maps to value’)
   </td>
  </tr>
  <tr>
   <td>relationship_predicate_id
   </td>
   <td>relationship_id predicate (‘equivalent’, ‘uphill’, ‘downhill’)
   </td>
  </tr>
  <tr>
   <td>confidence
   </td>
   <td>how confident the reviewer is in the mapping (0,9; 1,0, etc.)
   </td>
  </tr>
  <tr>
   <td>decision
   </td>
   <td>‘1’ if the mapping candidate was chosen as suitable, NULL – if the mapping candidate was rejected
   </td>
  </tr>
  <tr>
   <td>decision_date
   </td>
   <td>date of the decision about mapping candidate suitability
   </td>
  </tr>
  <tr>
   <td>target_concept_id
   </td>
   <td>concept_id of the Standard target concept
   </td>
  </tr>
  <tr>
   <td>target_concept_code
   </td>
   <td>concept_code of the Standard target concept
   </td>
  </tr>
  <tr>
   <td>target_concept_name
   </td>
   <td>concept_name of the Standard target concept
   </td>
  </tr>
  <tr>
   <td>target_concept_class_id
   </td>
   <td>concept_class_id of the Standard target concept
   </td>
  </tr>
  <tr>
   <td>target_sandard_concept
   </td>
   <td>standard_concept field of Standard target concept
   </td>
  </tr>
  <tr>
   <td>target_invalid reason
   </td>
   <td>invalid reason field of Standard target concept
   </td>
  </tr>
  <tr>
   <td>target_domain_id
   </td>
   <td>domain_id of the Standard target concept
   </td>
  </tr>
  <tr>
   <td>target_vocabulary_id
   </td>
   <td>vocabulary_id of the Standard target concept 
   </td>
  </tr>
  <tr>
   <td>mappings_origin
   </td>
   <td>information about the mapping sources
   </td>
  </tr>
  <tr>
   <td>mapping_valid_start_date
   </td>
   <td>relationship valid_start_date
   </td>
  </tr>
  <tr>
   <td>mapping_valid_end_date
   </td>
   <td>relationship valid_end_date
   </td>
  </tr>
</table>


<p>
We are currently implementing the developed CDE for the mapping refresh and harmonization across ICD family vocabularies. 
</p>
<ol>

<li>We gathered the ICD10, ICD10CM, and ICD9CM data from the automated and manual mapping tables. For local versions such as ICD10GM, ICD10CN, KCD7, and CIM10, only data from manual tables was inserted, as the majority of mappings for local versions are directly reused from ICD10 vocabulary. Unique pairs of source_code and target_concept_id were inserted, with the mapping origin preserved in the ‘mappings_origin’ field.

<li>For mapping refresh, we additionally include potential replacement mappings for source codes mapped to non-standard or invalid concepts. These mappings were proposed based on valid ‘Concept poss_eq to’ relationships or other suitable links.

<li>The concepts are then grouped into strict groups based on criteria, such as identical source_code_description or identical mappings for unprocessed source codes. The script groups the concepts as well as assigns a group name. 

<li>Once the concepts are grouped, we transfer the group_name, group_code, and mappings to table editor software for mapping curation and decision-making (Table 2). Medical terminologists could regroup the concepts if needed in the process of manual curation. 
</li>
</ol>
</li>
</ol>
<p>
<strong>Table 2. Example of the CDE at the manual work step</strong>
</p>
<p>


<img src="https://github.com/OHDSI/Vocabulary-v5.0/blob/Images/wiki_imgs/CDE/CDE_Fig3_(Table).png" width="" alt="alt_text" title="image_tooltip">

</p>
<p>
After the initial grouping and mapping curation, all members of a group are assigned the same target_concept_id, which was then implemented through each vocabulary load_stage (Fig.3). During the ICD overhaul this process resulted in the creation of 116,705 semantic groups across ICD vocabularies and the resolution of 3,032 mapping conflicts. 79 groups contained mapping incorporated from the community contributions, resulting in the harmonization of mappings of 350 concepts.
</p>
<p>


<img src="https://github.com/OHDSI/Vocabulary-v5.0/blob/Images/wiki_imgs/CDE/CDE_Fig3.png" width="" alt="alt_text" title="image_tooltip">
<br><strong>Fig.3 Representation of common data environment implementation result</strong>
</p>
<p>
Application of the Common Data Environment approach in source data processing can greatly improve efficiency in repetitive processes of data mapping. This approach can be efficiently implemented for both vocabularies and custom data, enhancing the accuracy of data processing, and ultimately leading to the creation of higher-quality OMOP CDM instances and offering greater consistency and reliability in research outcomes.
</p>
<p>
<strong>References</strong>
</p>
<ol>

<li><a href="https://ohdsi-europe.org/images/symposium-2022/posters/Irina_Zherko_poster_last_v_-_Ira_Zherko.pdf">I. Zherko et al Common data environment for source vocabularies mapping, Conference: OHDSI European Symposium 2022</a>

<li><a href="https://github.com/OHDSI/Vocabulary-v5.0/releases/tag/v20240229_1709217174.000000">https://github.com/OHDSI/Vocabulary-v5.0/releases/tag/v20240229_1709217174.000000</a>

<li><a href="https://www.ohdsi.org/wp-content/uploads/2023/07/4-Community-Contribution-to-the-OHDSI-Vocabularies-Oleg-Zhuk.png">O. Zhuk et al  Contribution to the OHDSI Vocabularies, User-Level QC and a New Entity Mapping System SSSOM, Conference: OHDSI European Symposium 2023</a>

<li>N. Matentzoglu et all A Simple Standard for Sharing Ontological Mappings (SSSOM), Database, Volume 2022, 2022, baac035, <a href="https://doi.org/10.1093/database/baac035">https://doi.org/10.1093/database/baac035</a>
</li>
</ol>