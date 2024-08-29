<h1><strong>ICD10CN</strong></h1>


<p>
ICD10CN is a local Chinese edition of <a href="https://www.ohdsi.org/web/wiki/doku.php?id=documentation:vocabulary:icd10">International classification of diseases 10</a>. It is notably different from other editions for including WHO classification for neoplasm morphologies (similar to <a href="https://www.ohdsi.org/web/wiki/doku.php?id=documentation:vocabulary:icdo3">ICDO3</a> vocabulary).
</p>
<h4><strong>Concept names</strong></h4>


<p>
Since the official release of ICD10CN does not include English translations, most displayed concept names were automatically translated in bulk with review pending. Some concept names are taken from matching concepts belonging to other classifications (namely ICD10 and ICDO3).
</p>
<p>
All concepts retain their original Chinese names as synonyms.
</p>
<h4><strong>Domains and Standard status</strong></h4>


<p>
All ICD10CN concepts are non-standard and most are mapped to standard Condition concepts from other <a href="https://www.ohdsi.org/web/wiki/doku.php?id=documentation:vocabulary:snomed">SNOMED-CT</a> and ICDO3.
</p>
<p>
Concepts in ICD10CN belong to the same domain as their mapping targets. Concepts without mapping are considered Observation.
</p>
<h4><strong>Concept Classes</strong></h4>


<p>
All concepts in ICD10CN belong to one of five classes:
</p>
<p>
<strong>1. ICD10 Hierarchy, ICD10 Chapter, ICD10 SubChapter</strong> These concepts represent hierarchical levels of ICD10CN.
</p>
<p>
<strong>2. ICD10 code</strong> These concepts represent usual billable codes for diagnoses.
</p>
<p>
<strong>3. ICD10 Histology</strong> These concepts represent histology of neoplastic diseases. These numeric codes consist of 6 characters.
</p>
<ul>

<li>First 4 digits represent morphology. Combinations meaning is shared with those in ICDO3 vocabulary.

<li>5th digit represents subtype of histologic diagnosis.

<li>6th digit separated by slash represents behaviour of the neoplasm.
</li>
</ul>
<h4><strong>Relationship and hierarchy</strong></h4>


<p>
Even though internal hierarchy is imported as is from sources, ICD10CN concepts do not form hierarchical relationships in OMOP CDM, because they are not considered Standard.
</p>
<p>
Only external relations ICD10CN concepts have are 'Maps to' relations sourced from matching concepts in ICD10 and ICDO3 vocabularies.
</p>