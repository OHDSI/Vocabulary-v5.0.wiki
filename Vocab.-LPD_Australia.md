<h1><strong>Longitudinal Patient Data Australia (IQVIA)</strong></h1>


<h2><strong>Overview</strong></h2>


<p>
This vocabulary represents medicinal products available on the Australian market. The vocabulary is licensed by the IQVIA.
</p>
<p>
<strong>Transformation</strong>
</p>
<p>
The procedures for transforming Concepts from the source to the OMOP Standard Vocabularies can be found <a href="https://github.com/OHDSI/Vocabulary-v5.0/tree/master/LPD_Australia">on the OHDSI GitHub</a>.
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
The LPD_Australia concepts are either attributive (Ingredient, Brand Name, Dose Form, Supplier) or source entries (Device, Drug Product).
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
   <td>Supplier
   </td>
  </tr>
  <tr>
   <td>Device
   </td>
  </tr>
  <tr>
   <td>Drug Product
   </td>
  </tr>
</table>


<h2><strong>Concept Relationships</strong></h2>


<h3><strong>LPD_Australia to Standard map</strong></h3>


<p>
LPD_Australia concepts with drug properties are mapped to Standard Concepts (originating from RxNorm, RxNorm Extension, or CVX vocabularies) through records in the CONCEPT_RELATIONSHIP table.
</p>
<h3><strong>Hierarchy</strong></h3>


<p>
LPD_Australia Concepts are mostly non-Standard Concepts and therefore do not participate in the hierarchy of the CONCEPT_ANCESTOR table. 
</p>