<h1><strong>CIViC vocabulary</strong></h1>


<h2><strong>Overview</strong></h2>


<p>
CIViC is an open access, open source, community-driven web resource for Clinical Interpretation of Variants in Cancer, available online at <a href="https://www.civicdb.org/">civicdb.org</a>. 
</p>
<h3><strong>Sources</strong></h3>


<p>
The source data is provided by <a href="https://civicdb.org/releases/main">https://civicdb.org/releases/main</a> in tsv format.
</p>
<p>
The V2 GraphQL CIViC API will be used to make the source retrieval and vocabulary maintenance efficient. 
</p>
<h3><strong>Transformation</strong></h3>


<p>
The procedures for transforming Concepts from the source to the OMOP Standard Vocabularies can be found<a href="https://github.com/OHDSI/Vocabulary-v5.0/tree/master/CIViC"> on the OHDSI GitHub</a>.
</p>
<h3><strong>Concept Names</strong></h3>


<p>
All Concepts’ names are coming from the variant source table field.
</p>
<h3><strong>Concept Code</strong></h3>


<p>
All Concepts’ codes are coming from the variant_id source table field.
</p>
<h3><strong>Standard Concepts</strong></h3>


<p>
All the CIViC concepts are not standard.
</p>
<h3><strong>Domains</strong></h3>


<p>
All the codes from CIViC are Measurement domain concepts. 
</p>
<h3><strong>Concept Classes</strong></h3>


<p>
The CIViC concepts have a Variant Concept Class.
</p>
<h2><strong>Concept Relationships</strong></h2>


<h3><strong>Hierarchy</strong></h3>


<p>
CIViC Concepts are non-Standard Concepts and therefore do not participate in the hierarchy of the CONCEPT_ANCESTOR table.
</p>
<h2><strong>Instructions for ETL</strong></h2>


<p>
All CIViC concepts are non-Standard. That means they have to be mapped to the corresponding Standard Concepts using the CONCEPT_RELATIONSHIP table ("Maps to" records). Most of them are mapped to single Concepts, generating one-to-one records in the CONCEPT_RELATIONSHIP table, but some of them create multiple records.
</p>