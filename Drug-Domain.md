
<h2><strong>Drug Domain</strong></h2>


<p>
The drug exposure domain concepts capture records about the utilization of a Drug when ingested or otherwise introduced into the body. A Drug is a biochemical substance formulated in such a way that when administered to a Person it will exert a certain physiological or biochemical effect. The following products are <strong>not</strong> considered Drugs, but Devices:
</p>
<ul>

<li>Diagnostic radiopharmaceuticals.

<li>Contrast material for imaging (barium sulfate, gadolinium, etc.).

<li>Nutritional products and supplements, including infant feeding. In reality that results in the slightly arbitrary and in some cases difficult to ascertain situation that solutions of salts are Drugs (hydrating patients and maintaining ionic balance), while the addition of nutrients such as glucose or vitamins makes them devices (feeding patients).

<li>Parenteral nutrition (aminoacids and/or lipid mixes).

<li>Solution for dialysis, catheter maintenance etc.

<li>Products directly derived from blood (erythrocytes, plasma, serum, thrombocytes), while immune globin or albumin preparations, monoclonal antibodies, coagulation factors and homeopathy derived from blood are Drugs.

<li>Transplants of any kind.

<li>Artificial saliva, artificial tears, and lubricants.

<li>Non-medicated cosmetics (creams, ointments, soaps, deodorants, shampoos), including SPF sunscreens.

<li>Glucometric strips, needles, tubes with anticoagulants, etc.

<li>Surgical materials like bone cement.

<li>Hemostatics materials (cellulose, flour, collagen, etc.).

<li>Disinfectants for inert surfaces.
</li>
</ul>
<p>
<strong>Devices that contain drug substances (e.g. bone cement with antibiotics) are considered Devices, but should obtain additional mapping to the Drug Domain concepts.</strong>
</p>
<p>
Drug domain Concepts should be used in the drug_concept_id of the DRUG_EXPOSURE the DRUG_ERA and the DOSE_ERA (both only at the Ingredient level) tables, or in the value_as_concept_id field of the OBSERVATION or MEASUREMENT table (e.g. for Measurements like “Plasma level”).
</p>
<h3><strong>Overall Structure</strong></h3>

![Drug Domain Classifications](https://github.com/user-attachments/assets/4bb9873d-05c5-4b9f-ac45-221317a6771d)
<p>
The Drug Domain consists of Source Concepts (below the horizontal line), Drugs (Standard Concepts) and Classifications (Classification Concepts). As usual, Source Concepts are non-Standard Concepts that are used as coding schemes in various databases. As such, they are mapped to Standard Concepts.
</p>
<p>
Standard Concepts are based on the <a href="hhttps://github.com/OHDSI/Vocabulary-v5.0/wiki/Vocab.-RxNorm">RxNorm</a> and <a href="https://github.com/OHDSI/Vocabulary-v5.0/wiki/Vocab.-RxNorm_Extension">RxNorm Extension</a> vocabularies. All Standard RxNorm and RxNorm Extension Concepts are used in the drug_concept_id fields.
</p>
<p>
RxNorm is the foundation for the combined Domain space. All valid RxNorm Concepts (invalid_reason is null) are used as Standard Concepts. However, RxNorm only contains Drug Concepts for products sold in the United States. All Concepts derived from international products are available in the RxNorm Extension vocabulary. Apart from the different vocabulary_id, both RxNorm and RxNorm Extension form a combined Concept space with identical rules for relationships and Concept Ancestry.
</p>
<p>
RxNorm and RxNorm Extension Concepts are hierarchical. Therefore the Concepts can also be used as Class Concepts: descendants of any Standard Concept in the CONCEPT_ANCESTOR table can expect to be a correct semantic match in a query. For example, a query for the descendants of an ingredient should turn up all drug products (Clinical Drug or Branded Drug) containing that ingredient.
</p>
<p>
On top of this combined RxNorm/RxNorm Extension Drug Domain are drug classification systems. These are derived from a variety of different vocabularies. <strong>Note:</strong> Any classification Concept may exist in different classifications, and therefore cannot be considered as unique. For example, NSAID Analgesics exist with very similar memberships as ETC, VA Class and SNOMED classes. <strong>Also note</strong>: Only ATC is defined for both RxNorm and RxNorm Extension drugs, and can therefore serve as a universal drug classification system for all drugs. The other classifications are defined for RxNorm, only, and future additions for subsets of RxNorm Extension.
</p>
<h3><strong>Concept Classes</strong></h3>


<p>
Those for the Source and Classification Concepts are specific to the source vocabulary (see there). The Concept Classes for the Drug Concepts are based on a subset of RxNorm <a href="https://www.nlm.nih.gov/research/umls/rxnorm/docs/2015/appendix5.html">Term Types</a>:
</p>

<table>
  <tr>
   <td><strong>Term Type</strong>
   </td>
   <td><strong>Name</strong>
   </td>
   <td><strong>Concept Class</strong>
   </td>
  </tr>
  <tr>
   <td>IN
   </td>
   <td>Ingredient
   </td>
   <td>Ingredient
   </td>
  </tr>
  <tr>
   <td>PIN
   </td>
   <td>Precise Ingredient
   </td>
   <td>Ingredient (standard_concept = NULL)
   </td>
  </tr>
  <tr>
   <td>MIN
   </td>
   <td>Multiple Ingredients
   </td>
   <td>Not implemented
   </td>
  </tr>
  <tr>
   <td>BN
   </td>
   <td>Brand Name
   </td>
   <td>Brand Name
   </td>
  </tr>
  <tr>
   <td>SCDC
   </td>
   <td>Semantic Clinical Drug Component
   </td>
   <td>Clinical Drug Component
   </td>
  </tr>
  <tr>
   <td>SCDF
   </td>
   <td>Semantic Clinical Drug Form
   </td>
   <td>Clinical Drug Form
   </td>
  </tr>
  <tr>
   <td>SCDG
   </td>
   <td>Semantic Clinical Dose Form Group
   </td>
   <td>Not implemented
   </td>
  </tr>
  <tr>
   <td>SCD
   </td>
   <td>Semantic Clinical Drug
   </td>
   <td>Clinical Drug or Quantified Clinical Drug
   </td>
  </tr>
  <tr>
   <td>SBDC
   </td>
   <td>Semantic Branded Drug Component
   </td>
   <td>Branded Drug Component
   </td>
  </tr>
  <tr>
   <td>SBDF
   </td>
   <td>Semantic Branded Drug Form
   </td>
   <td>Branded Drug Form
   </td>
  </tr>
  <tr>
   <td>SBDG
   </td>
   <td>Semantic Branded Dose Form Group
   </td>
   <td>Not implemented
   </td>
  </tr>
  <tr>
   <td>SBD
   </td>
   <td>Semantic Branded Drug
   </td>
   <td>Branded Drug or Quantified Branded Drug
   </td>
  </tr>
  <tr>
   <td>GPCK
   </td>
   <td>Generic Pack
   </td>
   <td>Clinical Pack
   </td>
  </tr>
  <tr>
   <td>BPCK
   </td>
   <td>Brand Name Pack
   </td>
   <td>Branded Pack
   </td>
  </tr>
  <tr>
   <td>DF
   </td>
   <td>Dose Form
   </td>
   <td>Dose Form
   </td>
  </tr>
  <tr>
   <td>DFG
   </td>
   <td>Dose Form Group
   </td>
   <td>Not implemented
   </td>
  </tr>
  <tr>
   <td>PSN
   </td>
   <td>Prescribable Name
   </td>
   <td>Not implemented
   </td>
  </tr>
  <tr>
   <td>SY
   </td>
   <td>Synonym
   </td>
   <td>Implemented in the CONCEPT_SYNONYM table
   </td>
  </tr>
  <tr>
   <td>TMSY
   </td>
   <td>Tall Man Lettering Synonym
   </td>
   <td>Not implemented
   </td>
  </tr>
  <tr>
   <td>ET
   </td>
   <td>Dose Form Entry Term
   </td>
   <td>Not implemented
   </td>
  </tr>
</table>


<p>
Concepts of the Concept Classses “Clinical Drug” and “Branded Drug” (SCD and SBD) of liquid formulations have their drug strength provided as concentrations, with or without the total quantity provided. That means, many of them exist in pairs. RxNorm does not represent this distinction using different Term Types, however, we defined additional Concept Classes “Quantified Clinical Drug” and “Quantified Branded Drug” for those drugs where a quantity factor is provided.
</p>
<p>
In addition to the RxNorm-derived Concept Classes, international coding schemes break drugs down according to their package or box size. This is due to the fact that prescription drugs are generally sold as prepackaged products, while most prescription drugs in the US get packaged at the time of the prescription filling in the pharmacy. Note, that these boxes are different from the RxNorm packs. Packs represent the smallest unit of drug product combinations, while boxes define the total amount of units sold as a product. In addition to boxes, international coding schemes also distinguish products of different manufacturers or resellers (suppliers). To make those coding schemes work seamlessly with the RxNorm system, additional Concept Classes were defined in the RxNorm Extension vocabulary:
</p>

<table>
  <tr>
   <td><strong>Vocab</strong>
   </td>
   <td><strong>Name</strong>
   </td>
   <td><strong>Ingredient</strong>
   </td>
   <td><strong>Drug strength</strong>
   </td>
   <td><strong>Dose form</strong>
   </td>
   <td><strong>Brand name</strong>
   </td>
   <td><strong>Quantity factor</strong>
   </td>
   <td><strong>Box size</strong>
   </td>
   <td><strong>Pack content</strong>
   </td>
   <td><strong>Supplier</strong>
   </td>
  </tr>
  <tr>
   <td rowspan="9" ><strong>RxNorm</strong>
   </td>
   <td>Ingredient
   </td>
   <td>x
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Clinical Drug Component
   </td>
   <td>x
   </td>
   <td>x
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Clinical Drug Form
   </td>
   <td>x
   </td>
   <td>
   </td>
   <td>x
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Clinical Drug
   </td>
   <td>x
   </td>
   <td>x
   </td>
   <td>x
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Branded Drug Component
   </td>
   <td>x
   </td>
   <td>x
   </td>
   <td>
   </td>
   <td>x
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Branded Drug Form
   </td>
   <td>x
   </td>
   <td>
   </td>
   <td>x
   </td>
   <td>x
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Branded Drug
   </td>
   <td>x
   </td>
   <td>x
   </td>
   <td>x
   </td>
   <td>x
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Clinical Pack
   </td>
   <td>x
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>x
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Branded Pack
   </td>
   <td>x
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>x
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>x
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td rowspan="2" ><strong>Rxnorm (not explicit)</strong>
   </td>
   <td>Quantified Clinical Drug
   </td>
   <td>x
   </td>
   <td>x
   </td>
   <td>x
   </td>
   <td>
   </td>
   <td>x
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Quantified Branded Drug
   </td>
   <td>x
   </td>
   <td>x
   </td>
   <td>x
   </td>
   <td>x
   </td>
   <td>x
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td rowspan="7" ><strong>RxNorm Extension</strong>
   </td>
   <td>Clinical Drug Box
   </td>
   <td>x
   </td>
   <td>x
   </td>
   <td>x
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>x
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Branded Drug Box
   </td>
   <td>x
   </td>
   <td>x
   </td>
   <td>x
   </td>
   <td>x
   </td>
   <td>
   </td>
   <td>x
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Quantified Clinical Box
   </td>
   <td>x
   </td>
   <td>x
   </td>
   <td>x
   </td>
   <td>
   </td>
   <td>x
   </td>
   <td>x
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Quantified Branded Box
   </td>
   <td>x
   </td>
   <td>x
   </td>
   <td>x
   </td>
   <td>x
   </td>
   <td>x
   </td>
   <td>x
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Clinical Pack Box
   </td>
   <td>x
   </td>
   <td>x
   </td>
   <td>x
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>x
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Branded Pack Box
   </td>
   <td>x
   </td>
   <td>x
   </td>
   <td>x
   </td>
   <td>x
   </td>
   <td>
   </td>
   <td>x
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Marketed Product
   </td>
   <td>x
   </td>
   <td>x
   </td>
   <td>x
   </td>
   <td>optional
   </td>
   <td>optional
   </td>
   <td>optional
   </td>
   <td>optional
   </td>
   <td>x
   </td>
  </tr>
</table>


<p>
This system of Concept Classes is fully normalized. I.e. that for each defined, say, Branded Drug there are the equivalent Clinical Drug, Clinical Drug Component, Branded Drug Component, Clinical Drug Form and Branded Drug Form available. For combination drugs with several Ingredients equivalent combinations are defined in the same manner. <strong>Note</strong> that the latter is not true for Clinical Drug Components. These only exist as single-ingredient Concepts. The reason for this is not discussed in the technical documentation by RxNorm. Ingredients are only defined as single Ingredients, RxNorm's MIN (Multiple Ingredients) are not implemented.
</p>
<h3><strong>Relationships</strong></h3>


<p>
As usual, all Source Concepts are mapped to the RxNorm or RxNorm Extension Concepts. The mapping is either constructed from the vocabulary source and in some cases curated by the vocabulary team. Generally, mappings are between equivalent Concept Classes, and if possible to Clinical or Branded Drugs, or more detailed Concept Classes further down in the hierarchy. However, in some cases this is not possible (e.g. when mapping Procedure Drugs) or if insufficient information is known about a Source Concept, at which point a more general Concept can be used. Such non-equivalent mappings are carried out as following:
</p>
<ul>

<li>One-to-many mappings to Ingredients or Clinical Drug Components

<li>One-to-one mappings to all other Concept Classes
</li>
</ul>
<p>
The internal relationships between Drug Concepts are derived from RxNorm relationships and extended to cover the additional Concept Classes of the RxNorm Extension vocabulary (“Drug” without any attribute means either “Clinical” or “Branded”):
</p>

<table>
  <tr>
   <td><strong>Source</strong>
   </td>
   <td><strong>Original name</strong>
   </td>
   <td><strong>relatinship_id</strong>
   </td>
   <td><strong>Connecting Concept Classes</strong>
   </td>
  </tr>
  <tr>
   <td rowspan="24" >RxNorm
   </td>
   <td>consists_of
   </td>
   <td>Consists of
   </td>
   <td>Drug or Quantified Drug and Drug Component
   </td>
  </tr>
  <tr>
   <td>constitutes
   </td>
   <td>Constitutes
   </td>
   <td>Drug Component and Drug or Quantified Drug
   </td>
  </tr>
  <tr>
   <td>contained_in
   </td>
   <td>Contained in
   </td>
   <td>Drug or Quantified Drug and Pack
   </td>
  </tr>
  <tr>
   <td>contains
   </td>
   <td>Contains
   </td>
   <td>Pack and Drug or Quantified Drug
   </td>
  </tr>
  <tr>
   <td>dose_form_of
   </td>
   <td>RxNorm dose form of
   </td>
   <td>Dose Form and Drug, Drug Form
   </td>
  </tr>
  <tr>
   <td>form_of
   </td>
   <td>Form of
   </td>
   <td>(Precise) Ingredient and Ingredient
   </td>
  </tr>
  <tr>
   <td>has_dose_form
   </td>
   <td>RxNorm has dose form
   </td>
   <td>Drug, Drug Form and Dose Form
   </td>
  </tr>
  <tr>
   <td>has_form
   </td>
   <td>Has form
   </td>
   <td>Ingredient and (Precise) Ingredient
   </td>
  </tr>
  <tr>
   <td>has_ingredient
   </td>
   <td>RxNorm has ing
   </td>
   <td>Clinical Drug Form/Component and Ingredient, and Branded Drug Form/Component and Brand Name. Not implemented between Branded Drug and Brand Name
   </td>
  </tr>
  <tr>
   <td>has_precise_ingredient
   </td>
   <td>Has precise ing
   </td>
   <td>Brand Name/Clinical Drug Component and (Precise) Ingredient
   </td>
  </tr>
  <tr>
   <td>has_quantified_form
   </td>
   <td>Has quantified form
   </td>
   <td>Drug and Quantified Drug
   </td>
  </tr>
  <tr>
   <td>has_tradename
   </td>
   <td>Has trade name
   </td>
   <td>Clinical and Branded Concept Class equivalents
   </td>
  </tr>
  <tr>
   <td>has_tradename
   </td>
   <td>Has brand name
   </td>
   <td>Ingredient and Brand Name
   </td>
  </tr>
  <tr>
   <td>ingredient_of
   </td>
   <td>RxNorm ing of
   </td>
   <td>Ingredient and Clinical Drug Form/Component, and Brand Name and Branded Drug Form/Component. Not implemented between Branded Drug and Brand Name
   </td>
  </tr>
  <tr>
   <td>inverse_isa
   </td>
   <td>RxNorm inverse is a
   </td>
   <td>Drug Form and Drug
   </td>
  </tr>
  <tr>
   <td>isa
   </td>
   <td>RxNorm is a
   </td>
   <td>Drug and Drug Form
   </td>
  </tr>
  <tr>
   <td>precise_ingredient_of
   </td>
   <td>Precise ing of
   </td>
   <td>(Precise) Ingredient and Brand Name/Clinical Drug Component
   </td>
  </tr>
  <tr>
   <td>quantified_form_of
   </td>
   <td>Quantified form of
   </td>
   <td>Quantified Drug and Drug
   </td>
  </tr>
  <tr>
   <td>reformulated_to
   </td>
   <td>Reformulated in
   </td>
   <td>Brand Name and Brand Name (name changes)
   </td>
  </tr>
  <tr>
   <td>reformulation_of
   </td>
   <td>Reformulation of
   </td>
   <td>Brand Name and Brand Name (name changes)
   </td>
  </tr>
  <tr>
   <td>tradename_of
   </td>
   <td>Trade Name of
   </td>
   <td>Branded and Clinical Concept Class equivalents
   </td>
  </tr>
  <tr>
   <td>tradename_of
   </td>
   <td>Brand name of
   </td>
   <td>Brand Name and Ingredient
   </td>
  </tr>
  <tr>
   <td>-
   </td>
   <td>Concept replaced by
   </td>
   <td>Concepts in RXNATOMARCHIVE with merged_to_rxcui information
   </td>
  </tr>
  <tr>
   <td>-
   </td>
   <td>Concept replaces
   </td>
   <td>Concepts in RXNATOMARCHIVE with merged_to_rxcui information
   </td>
  </tr>
  <tr>
   <td rowspan="6" >RxNorm Extension
   </td>
   <td>-
   </td>
   <td>Available as box
   </td>
   <td>Drug and Drug Box
   </td>
  </tr>
  <tr>
   <td>-
   </td>
   <td>Box of
   </td>
   <td>Drug Box and Drug
   </td>
  </tr>
  <tr>
   <td>-
   </td>
   <td>Has marketed form
   </td>
   <td>Drug and Marketed Product
   </td>
  </tr>
  <tr>
   <td>-
   </td>
   <td>Marketed form of
   </td>
   <td>Marketed Product and Drug
   </td>
  </tr>
  <tr>
   <td>-
   </td>
   <td>Has supplier
   </td>
   <td>Drug and Supplier
   </td>
  </tr>
  <tr>
   <td>-
   </td>
   <td>Supplier of
   </td>
   <td>Supplier and Drug
   </td>
  </tr>
</table>


<p>
For a discussion of the relationships between Drugs and Classifications and within Classifications please see the individual vocabulary sections.
</p>

Aside from regular tables (CONCEPT, CONCEPT_RELATIONSHIP, CONCEPT_ANCESTOR) there are two other tables that are used to represent the drugs and support analytics: drug_strength and pack_content.

<p>
<h3><strong>Drug Strength</strong></h3>
</p>
<p>
The Drug Domain has an additional DRUG_STRENGTH table defining the strength of each ingredient. This is defined for all Drug Concept Classes except Ingredient, Clinical Drug Form and Branded Drug Form, Dose Form, Brand Name and Supplier. The table specified dosage of each ingredient in the drug along with box size of the drug. Dosages are structured as solid (amount_value and amount_unit) or liquid (numerator/denominator_value and _unit).
</p>

<h3><strong>PACK CONTENT</strong></h3>
<p>
The PACK_CONTENT table contains structured content of drug Packs. Packs are fixed combination of individual Drugs (Clinical Drugs, Branded Drug, Quant Clin Drug, Quant Branded Drug, Marketed Product without box size information). For example, contraceptives may contain progesteron and estrogen in different combinations within a Pack, sufficient for a month (example: {14 (Estrogens, Conjugated (USP) 0.625 MG / Medroxyprogesterone 10 MG Oral Tablet) / 14 (Estrogens, Conjugated (USP) 0.625 MG Oral Tablet) } Pack). This table is supplemental information to support standardized analysis of drug utilization.
</p>
<p>
<strong>Structure of the pack_content table</strong>
</p>
<table>
  <tr>
   <td>Field
   </td>
   <td>Data Type
   </td>
   <td>Nullable
   </td>
   <td>Description
   </td>
  </tr>
  <tr>
   <td>pack_concept_id
   </td>
   <td>INT
   </td>
   <td>No
   </td>
   <td>The Concept representing the Pack
   </td>
  </tr>
  <tr>
   <td>drug_concept_id
   </td>
   <td>INT
   </td>
   <td>No
   </td>
   <td>The Concept representing the individual drug component inside the Pack.
   </td>
  </tr>
  <tr>
   <td>amount
   </td>
   <td>INT
   </td>
   <td>Yes
   </td>
   <td>The number of the above Drug  components in the Pack.
  </tr>
  <tr>
   <td>box_size
   </td>
   <td>INT
   </td>
   <td>Yes
   </td>
   <td>The number of Packs in a Drug Box.
  </tr>
</table>
