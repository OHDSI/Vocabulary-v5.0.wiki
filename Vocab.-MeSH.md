<h2><strong>MeSH</strong></h2>


<p>
MeSH stands for Medical Subject Heading and is a vocabulary used for indexing articles for <a href="https://www.ncbi.nlm.nih.gov/pubmed/">PubMed</a>, the US National Library of Medicine (NLM's) bibliographic database of biomedical literature. Each abstract in Pubmed has a set of search keywords assigned to it that are relevant to the content of the publication. These keywords are organized in MeSH.
</p>
<p>
MeSH is very large, and therefore only those Concepts are imported to the OMOP Standardized Vocabulary System that have a mapping to a Standard Concept in one of the vocabularies RxNorm, SNOMED, CPT4 and HCPCS. This is in contrast to all other vocabularies, which are loaded completely, including legacy Concepts.
</p>
<p>
The purpose of having MeSH Concepts in the OMOP Standard Vocabularies is exclusively for mapping scientific literature to relevant Standard Concepts to support research.
</p>
<h3><strong>Transformation</strong></h3>


<p>
The procedures for transforming Concepts from the source to the OMOP Standard Vocabularies can be found <a href="https://github.com/OHDSI/Vocabulary-v5.0/tree/master/MeSH">here</a>.
</p>
<h3><strong>Concept Names</strong></h3>


<p>
Concept Names are taken from the “str” field of the MRCONSO table of the UMLS metathesaurus.
</p>
<h3><strong>Concept Codes</strong></h3>


<p>
Concept Codes are taken from the “code” field of the MRCONSO table of the UMLS metathesaurus.
</p>
<h3><strong>Standard Concepts</strong></h3>


<p>
All MeSH Concepts are non-Standard.
</p>
<h3><strong>Concept Classes</strong></h3>


<p>
Two types of MeSH Concepts are incorporated into the vocabularies: Main Headings and Supplementary Concepts. Maing Headings, also known as Descriptors, are used to index the abstracts in Pubmed. Supplementary Concepts are used to index chemicals, drugs, and other concepts such as rare diseases.
</p>

<table>
  <tr>
   <td><strong>Concept Class</strong>
   </td>
   <td><strong>Notes</strong>
   </td>
  </tr>
  <tr>
   <td>Main Heading
   </td>
   <td>The concept_code always starts with D
   </td>
  </tr>
  <tr>
   <td>Suppl Concept
   </td>
   <td>The concept_code always starts with C
   </td>
  </tr>
  <tr>
   <td>Condition
   </td>
   <td>Only deprecated legacy concepts
   </td>
  </tr>
  <tr>
   <td>Drug
   </td>
   <td>Only deprecated legacy concepts
   </td>
  </tr>
  <tr>
   <td>Measurement
   </td>
   <td>Only deprecated legacy concepts
   </td>
  </tr>
  <tr>
   <td>Observation
   </td>
   <td>Only deprecated legacy concepts
   </td>
  </tr>
  <tr>
   <td>Procedure
   </td>
   <td>Only deprecated legacy concepts
   </td>
  </tr>
</table>


<h3><strong>Domains</strong></h3>


<p>
For each MeSH Concept, the Domain is inferred from the Concept it is mapped to.
</p>

<table>
  <tr>
   <td><strong>Domain</strong>
   </td>
   <td><strong>Count (May 2016)</strong>
   </td>
  </tr>
  <tr>
   <td>Condition
   </td>
   <td>5022
   </td>
  </tr>
  <tr>
   <td>Drug
   </td>
   <td>3991
   </td>
  </tr>
  <tr>
   <td>Measurement
   </td>
   <td>217
   </td>
  </tr>
  <tr>
   <td>Procedure
   </td>
   <td>749
   </td>
  </tr>
</table>


<h3><strong>Concept Relationships</strong></h3>


<p>
There are only mapping relationships defined for MeSH.
</p>
<h3><strong>Hierarchy</strong></h3>


<p>
MeSH Concepts are non-Standard Concepts and therefore do not participate in the hierarchy of the CONCEPT_ANCESTOR table. The hierarchical relationships MeSH Concepts have to each other, in particular the Supplementary Concepts have to the Main Headings, are not reproduced in the OMOP Standard Vocabularies.
</p>