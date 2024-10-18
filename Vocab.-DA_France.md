<h1><strong>Disease Analyzer France (IQVIA)</strong></h1>


<h2><strong>Overview</strong></h2>


<p>
This vocabulary represents medicinal products available on the French market. The vocabulary is licensed by the IQVIA.
</p>
<p>
<strong>Transformation</strong>
</p>
<p>
The procedures for transforming Concepts from the source to the OMOP Standard Vocabularies can be found <a href="https://github.com/OHDSI/Vocabulary-v5.0/blob/master/DA_France/load_stage.sql">on the OHDSI GitHub</a>. 
</p>
<h3><strong>Concept Names</strong></h3>


<p>
The names of source concepts are assigned based on the set of available attributes, directly extracted from the source data.
</p>
<h3><strong>Concept Code</strong></h3>


<p>
The concept_code values related to source concepts (eg. Devices or fully defined drugs) are inherited from the source data, while attributive concepts (eg. Ingredients or Brand names) are OMOP-generated in the majority of cases.
</p>
<h3><strong>Standard Concepts</strong></h3>


<p>
All Drug concepts are Non-Standard. The majority of the concepts are mapped to standard drugs in the RxNorm, RxNorm Extension, or CVX vocabularies. The Device portion of vocabulary is standard.
</p>
<h3><strong>Domains</strong></h3>


<p>
All concepts belong to either Drug or Device domains.
</p>
<h3><strong>Concept Classes</strong></h3>


<p>
The DA_France concepts are either attributive (Ingredient, Brand Name, Dose Form, Unit) or source entries (Drug Product, Branded Drug, etc.)
</p>

<table>
  <tr>
   <td>Ingredient
   </td>
  </tr>
  <tr>
   <td>Brand Name
   </td>
  </tr>
  <tr>
   <td>Dose Form
   </td>
  </tr>
  <tr>
   <td>Unit
   </td>
  </tr>
  <tr>
   <td>Drug Product
   </td>
  </tr>
  <tr>
   <td>Branded Drug
   </td>
  </tr>
  <tr>
   <td>Branded Drug Comp
   </td>
  </tr>
  <tr>
   <td>Branded Drug Form
   </td>
  </tr>
  <tr>
   <td>Clinical Drug Comp
   </td>
  </tr>
  <tr>
   <td>Device
   </td>
  </tr>
  <tr>
   <td>Clinical Drug
   </td>
  </tr>
  <tr>
   <td>Clinical Drug Box
   </td>
  </tr>
  <tr>
   <td>Clinical Drug Form
   </td>
  </tr>
  <tr>
   <td>Quant Branded Drug
   </td>
  </tr>
  <tr>
   <td>Branded Drug Box
   </td>
  </tr>
  <tr>
   <td>Quant Clinical Drug
   </td>
  </tr>
  <tr>
   <td>Quant Clinical Box
   </td>
  </tr>
  <tr>
   <td>Supplement
   </td>
  </tr>
</table>


<p>
<strong>Concept Relationships</strong>
</p>
<h3><strong>DA_France to Standard map</strong></h3>


<p>
DA_France concepts with drug properties are mapped to Standard Concepts (originating from RxNorm, RxNorm Extension, or CVX vocabularies) through records in the CONCEPT_RELATIONSHIP table.
</p>
<h3><strong>Hierarchy</strong></h3>


<p>
DA_France Concepts are mostly non-Standard Concepts and therefore do not participate in the hierarchy of the CONCEPT_ANCESTOR table. 
</p>