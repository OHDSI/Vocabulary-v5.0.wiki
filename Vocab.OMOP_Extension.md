
<h2>Scope of the vocabulary</h2>


<p>
OMOP Extension is an in-house multi-domain terminology system, created and maintained by the OHDSI community. The concepts that could not be found among existing standardised vocabularies can be added to the OMOP Extension vocabulary if they possess interest within the community.
</p>
<p>
Some use cases are out of scope for OMOP Extension and require their terminologies:
</p>
<ul>

<li>Drug Domain that goes to the <a href="https://athena.ohdsi.org/search-terms/terms?vocabulary=RxNorm+Extension&page=1&pageSize=500&query=">RxNorm Extension</a> vocabulary

<li>Genomic data (<a href="https://athena.ohdsi.org/search-terms/terms?vocabulary=OMOP+Genomic&page=1&pageSize=500&query=">OMOP Genomic</a> vocabulary)

<li>Cancer data (<a href="https://athena.ohdsi.org/search-terms/terms?vocabulary=Cancer+Modifier&page=1&pageSize=500&query=">Cancer modifier</a> vocabulary)

<li>Units (<a href="https://athena.ohdsi.org/search-terms/terms?vocabulary=UCUM&page=1&pageSize=500&query=">UCUM</a> vocabulary)
</li>
</ul>
<p>
OMOP Extension appeared in OMOP during the COVID-19 Study-a-thon as the urgent response to the needs for observational research on COVID-19, and the first concepts were devoted to COVID-19 diagnosis, lab tests, and epidemiological features.
</p>
<p>
Currently, it has become a large collection of scales (psychiatric, quality of life, ophthalmic, etc.), concepts to represent a history of events, measurements (cardiac, parasites detection, lung function assessment, etc.), procedures, substances, and continues to expand and improve.
</p>
<p>
The content is authored by the OHDSI vocabulary team or may be suggested through the <a href="https://github.com/OHDSI/Vocabulary-v5.0/wiki/Community-contribution">community contribution</a>.
</p>
<h2>Concept names</h2>


<p>
Concept names are built according to the principle of naming in SNOMED. Concept name provides each code with a structured fully specified name that unambiguously describes its meaning. The concept name is defined in a reference language (the language of first use). Less common names and translations to other languages find their place in the CONCEPT_SYNONYM table as synonyms.
</p>
<h2>Concept codes</h2>


<p>
Concept codes have an “OMOP” prefix in the beginning to provide code uniqueness. E. g. “OMOP4873907” for <a href="https://athena.ohdsi.org/search-terms/terms/756039">Respiratory infection caused by COVID-19</a>.
</p>
<h2>Domains</h2>


<p>
Classic domains are used in the OMOP Extension vocabulary: Condition, Measurement, Observation, Procedure. They are assigned according to <a href="https://ohdsi.github.io/CommonDataModel/cdm54.html#Clinical_Data_Tables">CDM specification</a>.
</p>
<h2>Concept_classes</h2>


<p>
Concept classes are assigned according to the logic of SNOMED. So the same concept classes are used in the OMOP Extension. E. g. “Event”, “Qualifier Value”, “Substance”, “Staging / Scales” etc.
</p>
<p>
One concept class outside of SNOMED logic is the <a href="https://athena.ohdsi.org/search-terms/terms?vocabulary=OMOP+Extension&conceptClass=Precoordinated+pair&page=1&pageSize=15&query=">Precoordinated pair</a>. This class is used for precoordinated Question/answer and Variable/Value pairs. 
</p>
<h2>Standard concepts</h2>


<p>
All concepts are Standard, excluding concepts that have lost relevance and become non-standard.
</p>
<h2>Internal and external relationships</h2>


<p>
Internal relationships include hierarchical “Is a/Subsumes” relationships and “Maps to” for non-standard concepts. 
</p>