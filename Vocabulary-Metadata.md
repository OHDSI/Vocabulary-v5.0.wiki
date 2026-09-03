<h1>Content</h1>

<p>
<a href="https://github.com/OHDSI/Vocabulary-v5.0/wiki/Vocabulary-Metadata/#description">Description</a>
</p>
<p>
<a href="https://github.com/OHDSI/Vocabulary-v5.0/wiki/Vocabulary-Metadata/#metadata-tables">Metadata tables</a>
</p>
<p>
<a href="https://github.com/OHDSI/Vocabulary-v5.0/wiki/Vocabulary-Metadata/#visualized-metadata">Visualized metadata</a>
</p>
<p>
<a href="https://github.com/OHDSI/Vocabulary-v5.0/wiki/Vocabulary-Metadata/#ddl">DDL</a>
</p>
<p>
<a href="https://github.com/OHDSI/Vocabulary-v5.0/wiki/Vocabulary-Metadata/#download-metadata">Download Metadata</a>
</p>
<p>
<a href="https://github.com/OHDSI/Vocabulary-v5.0/wiki/Vocabulary-Metadata/#references">References</a>
</p>
<h1>Description</h1>


<p>
Additional metadata for the Vocabularies is stored in two tables:
</p>
<ul>

<li>concept_metadata (stores metadata for concepts)

<li>concept_relationship_metadata (stores metadata for a relationship between two concepts)
</li>
</ul>
<h1>Metadata tables</h1>


<h2>concept_metadata table</h2>


<p>
The concept_metadata table stores metadata for each concept from the concept table.
</p>
<p>
The link between the concept table and the concept_metadata table is carried out by the concept_id field.
</p>
<p>
<br>Table 1. Structure of the concept_metadata table
</p>

<table>
  <tr>
   <td>Field
   </td>
   <td>Data Type
   </td>
   <td>Nullable
   </td>
   <td>Accepted values
   </td>
   <td>Description
   </td>
  </tr>
  <tr>
   <td>concept_id
   </td>
   <td>INT
   </td>
   <td>No
   </td>
   <td>
   </td>
   <td>Foreign key to the concept table
   </td>
  </tr>
  <tr>
   <td>concept_category
   </td>
   <td>VARCHAR (20)
   </td>
   <td>Yes
   </td>
   <td>NULL, A, SA, SC, M, V
<p>
A – attribute of a clinical event rather than the event itself (e.g., Dose Form, Brand Name) in a reference terminology (e.g., RxNorm Extension). Non-standard by design.
<p>
SA – attribute of a clinical event in a source vocabulary. Should be mapped to A in the reference terminology.
<p>
SC – source classification term in traditionally non-standard vocabularies.
<p>
M – metadata (e.g. SNOMED relationships and models).
<p>
V – void (formerly 'junk') codes (cannot be mapped due to incompatibility with OMOP model). Include flavors of NULL, codes not in scope, etc.
   </td>
   <td>If the concept can be mapped and is not mapped, it SHOULD be mapped. Otherwise, it is a void (non-mappable) and SHOULD NOT be mapped
   </td>
  </tr>
  <tr>
   <td>reuse_status
   </td>
   <td>VARCHAR (20)
   </td>
   <td>Yes
   </td>
   <td>NULL - reuse either not assessed or not detected
<p>
R - Designates that code is Reusable; no information available on temporal context of Reuse; state of name in concept table is undetermined;
<p>
RF -Designates that code is Reused in Future; current state of concept in concept table displays historically valid attributes (name, validity dates) provided by source
<p>
RP - Designates that code is Reused in Past; current state of concept in concept table displays actual valid attributes (name, validity dates) provided by source
   </td>
   <td>Determines if code is reused or not;
<p>
Reuse complete change of semantics of code depending on its utilization time
   </td>
  </tr>
</table>


<h2>concept_relationship_metadata table</h2>


<p>
The concept_relationship_metadata table stores metadata for each relationship between concepts from the concept_relationship table.
</p>
<p>
The link between the concept_relationship table and the concept_relationship_metadata table is carried out by the concept_id_1, concept_id_2 and relationship_id fields.
</p>
<p>
Table 2. Structure of the concept_relationship_metadata table
</p>

<table>
  <tr>
   <td>Field
   </td>
   <td>Data Type
   </td>
   <td>Nullable
   </td>
   <td>Accepted values
   </td>
   <td>Description
   </td>
  </tr>
  <tr>
   <td>concept_id_1
   </td>
   <td>INT
   </td>
   <td>NO
   </td>
   <td>
   </td>
   <td rowspan="3" >Foreign key to the concept_relationship table
   </td>
  </tr>
  <tr>
   <td>concept_id_2
   </td>
   <td>INT
   </td>
   <td>NO
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>relationship_id
   </td>
   <td>VARCHAR(20)
   </td>
   <td>NO
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>relationship_predicate_id
   </td>
   <td>VARCHAR(20)
   </td>
   <td>Yes
   </td>
   <td>exactMatch,
<p>
broadMatch
<p>
narrowMatch
   </td>
   <td>measure of mapping precision
   </td>
  </tr>
  <tr>
   <td>relationship_group
   </td>
   <td>INT
   </td>
   <td>Yes
   </td>
   <td>1, 2, 3, NULL
<p>
Indicator of logical group of relationships designed to minimize unnecessary Variabe-Value permutations or strictly link several Variables(Events);
   </td>
   <td>1, 2, 3, NULL
<p>
An indicator of a logical group of relationships designed to minimize unnecessary Variable-Value permutations or strictly link several Variables(Events);
   </td>
  </tr>
  <tr>
   <td>mapping_source
   </td>
   <td>VARCHAR(50)
   </td>
   <td>Yes
   </td>
   <td>Libraries and reference sets: UMLS, MEDDRA - SNOMED, OHDSI; etc
<p>
Tools: USAGI, BuilderRxE, LLM; etc
   </td>
   <td>Indicator of what library(-ies) and/or tool(s) was/were used to automate mapping;
   </td>
  </tr>
  <tr>
   <td>confidence
   </td>
   <td>FLOAT
   </td>
   <td>Yes
   </td>
   <td>0 - 1
   </td>
   <td>The strength of evidence, how confident you are in mappings
   </td>
  </tr>
  <tr>
   <td>mapping_tool
   </td>
   <td>VARCHAR(50)
   </td>
   <td>Yes
   </td>
   <td>AM-lib_C - stands for automapping via library, curated;
<p>
AM-lib_U - stands for automapping via library, uncurated;
<p>
AM-tool_C - stands for automapping via tool, curated;
<p>
AM-tool_U - stands for automapping via tool, uncurated;
<p>
MM_C - stands for manual mapping, curated;
<p>
MM_U - stands for manual mapping, uncurated;
<p>
NULL- mapping approach is not specified, likely manual;
   </td>
   <td>Indicator of mapping approach with its curation status (controlled/curated or uncontrolled/uncurated).
   </td>
  </tr>
  <tr>
   <td>mapper
   </td>
   <td>VARCHAR(50)
   </td>
   <td>Yes
   </td>
   <td>OZ; AD; VK, etc.
   </td>
   <td>The person who performed the mapping.
   </td>
  </tr>
  <tr>
   <td>reviewer
   </td>
   <td>VARCHAR(50)
   </td>
   <td>Yes
   </td>
   <td>OZ; AD; VK, etc.
   </td>
   <td>The person who performed the review.
   </td>
  </tr>
</table>


<h1></h1>


<h1>Visualized metadata</h1>


<p>
<img src="https://github.com/OHDSI/Vocabulary-v5.0/blob/reuse_metadata/wiki_imgs/Metadata/concept_relationship_metadata.png" title="metadata 1">
</p>
<p>
<img src="https://github.com/OHDSI/Vocabulary-v5.0/blob/reuse_metadata/wiki_imgs/Metadata/metadata_mapping.png" title="metadata 2">
</p>
<p>

<h1>DDL</h1>


<p>
The DDL scripts for the <code>concept_metadata</code> and <code>concept_relationship_metadata</code> tables are included in the official OMOP CDM v5.5 DDL:
</p>
<p>
<a href="https://github.com/OHDSI/CommonDataModel/tree/main/inst/ddl/5.5">OMOP CDM v5.5 DDL scripts at OHDSI/CommonDataModel</a>
</p>
<h1>Download Metadata</h1>


<p>
Starting with the <a href="https://github.com/OHDSI/Vocabulary-v5.0/releases/tag/v20260829_1787988737.000000">v20260829 release</a>, the <code>concept_metadata</code> and <code>concept_relationship_metadata</code> tables are distributed through <a href="https://athena.ohdsi.org/vocabulary/list">Athena</a> as part of the Standardized Vocabularies download.
</p>
<p>
Before v20260829, metadata was distributed in the assets of the following GitHub releases:
</p>
<ul>

<li><a href="https://github.com/OHDSI/Vocabulary-v5.0/releases/expanded_assets/v20240830_1725004358.000000">Metadata assets for v20240830</a>
</li>
<li><a href="https://github.com/OHDSI/Vocabulary-v5.0/releases/expanded_assets/v20250227_1740652703.000000">Metadata assets for v20250227</a>
</li>
<li><a href="https://github.com/OHDSI/Vocabulary-v5.0/releases/expanded_assets/v20250827_1756288395.000000">Metadata assets for v20250827</a>
</li>
<li><a href="https://github.com/OHDSI/Vocabulary-v5.0/releases/expanded_assets/v20260227_1772176757.000000">Metadata assets for v20260227</a>
</li>
</ul>
<p>
Metadata is provided in CSV files that can be imported into a database.
</p>

<h1>References</h1>


<p>
The attributes in the <code>CONCEPT_RELATIONSHIP_METADATA</code> table have been developed with members of the <a href="https://monarchinitiative.org/">Monarch Initiative</a> and are based on the <a href="https://mapping-commons.github.io/sssom/">Simple Standard for Sharing Ontological Mappings (SSSOM)</a>.
</p>
