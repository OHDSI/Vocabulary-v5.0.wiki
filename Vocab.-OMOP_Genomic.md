<h1><strong>OMOP Genomic</strong></h1>

<h2><strong>Overview</strong></h2>


<p>
There is no comprehensive genomic terminology available in the public domain that would support the harmonization of genomic oncology data, which is necessary for standardized analytics in a research network. 
</p>
<p>
To address these challenges and to allow the interoperability between genomic data and clinical care, a collaboration between the OHDSI Oncology Workgroup and the VICC consortium developed a canonical representation of equivalent variants to serve as standard concepts in the OMOP Standardized Vocabularies. 
</p>
<h3><strong>Sources</strong></h3>


<p>
The following ontologies were incorporated:
</p>
<ul>

<li>HGNC (HUGO Gene Nomenclature Committee, <a href="https://www.genenames.org/">https://www.genenames.org/</a>)</li>

<li>ClinVar (<a href="https://www.ncbi.nlm.nih.gov/clinvar/">https://www.ncbi.nlm.nih.gov/clinvar/</a>)</li>

<li>CiVIC (Clinical Interpretation of Variants in Cancer, <a href="https://civicdb.org/home">https://civicdb.org/home</a>)</li>

<li>NCIt (National Cancer Institute Thesaurus, <a href="https://ncithesaurus.nci.nih.gov/ncitbrowser/">https://ncithesaurus.nci.nih.gov/ncitbrowser/</a>)</li>

<li>CGI (Cancer Genome Interpreter, <a href="https://www.cancergenomeinterpreter.org/home">https://www.cancergenomeinterpreter.org/home</a>)</li>

<li>CAP (College of American Pathologists Cancer Checklists, <a href="https://www.cap.org/)">https://www.cap.org/)</a></li>

<li>JAX CKB (The Clinical Knowledgebase by The Jackson Laboratory, <a href="https://www.jax.org/clinical-genomics/ckb%23)">https://www.jax.org/clinical-genomics/ckb#)</a></li>
</ul>
<h3><strong>Transformation</strong></h3>


<p>
The procedures for transforming Concepts from the source to the OMOP Standard Vocabularies can be found <a href="https://github.com/OHDSI/Vocabulary-v5.0/tree/master/OMOP%20Genomic">on the OHDSI GitHub</a>. The current version of the OMOP Genomic vocabulary is powered by KOIOS.
</p>
<p>
<a href="https://github.com/OHDSI/Koios">KOIOS</a> is an open source tool developed and supported by the OHDSI Oncology WG that allows users to combine their variant data with the OMOP Genomic Vocabulary in order to generate a set of genomic standard concept IDs from raw patient-level genomic data.
</p>
<h3><strong>Concept Names</strong></h3>



<table>
  <tr>
   <td>Concept Class
   </td>
   <td>Mechanism
   </td>
   <td>Example
   </td>
  </tr>
  <tr>
   <td>Structural Variant
   </td>
   <td>1. (type of variation(e.g. del/ins/t))(chromosomal coordinate 1)(chromosomal coordinate 2) measurement
<p>
2. Trisomy/Monosomy/Tetrasomy (chromosome) measurement
<p>
3. Microsatellite Instability (MSS) (Effected Locus) measurement
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/19641109">del(1)(p11) measurement</a>
   </td>
  </tr>
  <tr>
   <td>Gene RNA Variant
   </td>
   <td>(Type of Variation) of (Short Variant detail, e.g. A > G, where applicable)
<p>
OR
<p>
(Type of Variation) of (Short Variant detail, e.g. A > G, where applicable)
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/19594463">A1CF transcript: Substitution in position 100 of G replaced by A measurement</a>
   </td>
  </tr>
  <tr>
   <td>Gene Protein Variant
   </td>
   <td>(Type of Variation) of (Protein detail, e.g. A > E, where applicable)
<p>
OR
<p>
(Type of Variation) of (Protein detail, e.g. A > E, where applicable)
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/19591800">A1CF protein: Substitution in position 34 of E replaced by A measurement</a>
   </td>
  </tr>
  <tr>
   <td>Genetic Variation
   </td>
   <td>(Gene Symbol) (Long gene name) gene variant measurement
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/35949111">A1BG (alpha-1-B glycoprotein) gene variant measurement</a>
   </td>
  </tr>
  <tr>
   <td>Gene Variant
   </td>
   <td>(Gene Symbol 1):(Gene Symbol 2) gene fusion measurement
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/19643826">A2M::ALK gene fusion measurement</a>
   </td>
  </tr>
  <tr>
   <td>Gene DNA Variant
   </td>
   <td>(Type of Variation) in (Coordinate 1) of (Short Variant detail, e.g. A > G, where applicable)
<p>
OR
<p>
(Type of Variation) in (Coordinate 1) to (Coordinate 2, where applicable) of (Short Variant detail, e.g. A > G, where applicable)
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/19545682">A1CF on GRCh38 chr10: Substitution in position 50844121 of T replaced by G measurement</a>
   </td>
  </tr>
</table>


<h3><strong>Concept Code</strong></h3>


<p>
Concept Codes were generated as OMOP#  where # is a number that is not equal to the # of another concept.
</p>
<h3><strong>Standard Concepts</strong></h3>


<p>
All Valid OMOP Genomic concepts are Standard.
</p>
<h3><strong>Domains</strong></h3>


<p>
All concepts belong to the Measurement domain.
</p>
<h3><strong>Concept Classes</strong></h3>



<table>
  <tr>
   <td>Genetic Variation
   </td>
  </tr>
  <tr>
   <td>Gene Variant
   </td>
  </tr>
  <tr>
   <td>Structural Variant
   </td>
  </tr>
  <tr>
   <td>Gene DNA Variant
   </td>
  </tr>
  <tr>
   <td>Gene RNA Variant
   </td>
  </tr>
  <tr>
   <td>Gene Protein Variant
   </td>
  </tr>
</table>


<h2><strong>Concept Relationships</strong></h2>


<h3><strong>Hierarchy</strong></h3>


<p>
Based on knowledge about the processes of transcription and translation, the following hierarchy of concepts was introduced in OMOP Genomic:
<p>
<img src="https://github.com/OHDSI/Vocabulary-v5.0/blob/OMOP_Genomic_feb_2024/wiki_imgs/OMOP_genomic_relationships.png" width="30%" alt="Please check the wiki_imgs folder" title="image_tooltip">
</p>
</p>
<h2><strong>Instructions for ETL</strong></h2>


<p>
Some OMOP Genomic concepts are non-Standard. That means they have to be mapped to the corresponding Standard Concepts using the CONCEPT_RELATIONSHIP table ("Maps to" records). 
</p>
<p>
Part of Standard Concepts (with Concept Class Genetic Variation) have Valid relationships Mapped from and Subsumes with CPT4 and HCPCS Vocabularies. A few Standard Concepts (with Concept Class Structural Variant) have Valid relationships Variant of with SNOMED Vocabulary. 
</p>
<p>
Most OMOP Genomic Concepts create multiple records in the CONCEPT_RELATIONSHIP table, but some of them are mapped to single Concepts, generating one-to-one records.
</p>