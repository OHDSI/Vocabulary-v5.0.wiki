<h2><strong>RxNorm</strong></h2>


<p>
RxNorm is US-specific terminology for normalizing drug names and supporting interoperability between health systems. 
</p>
<p>
RxNorm contains the names of prescription and many over-the-counter drugs available in the United States. Non-therapeutic radiopharmaceuticals, bulk powders, contrast media, food, dietary supplements, medical devices, and homeopathy are out-of-scope for RxNorm.
</p>
<h3><strong>Sources</strong></h3>


<p>
RxNorm Vocabulary is created and supported by the <a href="https://www.nlm.nih.gov/research/umls/rxnorm/index.html">National Library of Medicine (NLM)</a> and distributed within the scope of the Unified Medical Language System (UMLS) source.
</p>
<h3><strong>Transformation</strong></h3>


<p>
The processing script that follows these instructions can be found <a href="https://github.com/OHDSI/Vocabulary-v5.0/tree/master/RxNorm">here</a>.
</p>
<h3><strong>Concept Name and Concept Code</strong></h3>


<p>
Concept codes are leveraged from the <em>code </em>field of the source <em>rxnconso </em>table. Concept names are assigned according to the <em>str </em>field of the source <em>rxnconso </em>table.
</p>
<h3><strong>Standard Concepts</strong></h3>


<p>
Concepts that belong to the Branded Dose Group, Clinical Dose Group, and Dose Form Group concept classes are Classification concepts.
</p>
<p>
Concepts that belong to the Precise Ingredient, Multiple Ingredients, Dose Form, and Brand Name concept classes are non-Standard. 
</p>
<p>
Other valid RxNorm concepts are Standard.
</p>
<h3><strong>Domains</strong></h3>


<p>
All RxNorm concepts belong to the Drug domain.
</p>
<h3><strong>Concept Classes</strong></h3>


<p>
RxNorm forms the structure and the core content of the Drug domain. It includes the following concept classes:
</p>

<table>
  <tr>
   <td><strong>Concept Class</strong>
   </td>
   <td><strong>Composed of</strong>
   </td>
  </tr>
  <tr>
   <td>Quantified Branded Drug
   </td>
   <td>Ingredients, their strength, form, brand name, size
   </td>
  </tr>
  <tr>
   <td>Quantified Clinical Drug
   </td>
   <td>Ingredients, their strength, form, size
   </td>
  </tr>
  <tr>
   <td>Branded Pack
   </td>
   <td>Branded Drugs, their number (box size is optional)
   </td>
  </tr>
  <tr>
   <td>Clinical Pack
   </td>
   <td>Clinical Drugs, their number (box size is optional)
   </td>
  </tr>
  <tr>
   <td>Branded Drug
   </td>
   <td>Ingredients, their strength, form, brand name
   </td>
  </tr>
  <tr>
   <td>Clinical Drug
   </td>
   <td>Ingredient, their strength, form
   </td>
  </tr>
  <tr>
   <td>Branded Drug Form
   </td>
   <td>Ingredient, form, brand name
   </td>
  </tr>
  <tr>
   <td>Clinical Drug Form
   </td>
   <td>Ingredient, form
   </td>
  </tr>
  <tr>
   <td>Branded Drug Component
   </td>
   <td>Ingredient, strength, brand name
   </td>
  </tr>
  <tr>
   <td>Clinical Drug Component
   </td>
   <td>Ingredient, strength
   </td>
  </tr>
  <tr>
   <td>Branded Dose Group
   </td>
   <td>Brand name, form
   </td>
  </tr>
  <tr>
   <td>Clinical Dose Group
   </td>
   <td>Ingredient, form
   </td>
  </tr>
  <tr>
   <td>Dose Form Group
   </td>
   <td>Form
   </td>
  </tr>
  <tr>
   <td>Dose Form
   </td>
   <td>Form
   </td>
  </tr>
  <tr>
   <td>Brand Name
   </td>
   <td>Brand name
   </td>
  </tr>
  <tr>
   <td>Ingredient
   </td>
   <td>Ingredient
   </td>
  </tr>
  <tr>
   <td>Multiple Ingredients
   </td>
   <td>Ingredient
   </td>
  </tr>
  <tr>
   <td>Precise Ingredient
   </td>
   <td>Ingredient
   </td>
  </tr>
</table>


<h2><strong>Concept Relationships</strong></h2>


<h3><strong>Hierarchy</strong></h3>


<p>
 The hierarchy of the RxNorm is created using various types of relationships:
</p>


<li>Internal RxNorm relationships between Drug Products or their derivatives : 

<table>
  <tr>
   <td>
<strong>Concept Class 1</strong></li>
   </td>
   <td><strong>Concept Class 2</strong>
   </td>
   <td><strong>Relationship ID</strong>
   </td>
  </tr>
  <tr>
   <td>Brand Name
   </td>
   <td>Branded Drug
   </td>
   <td>Brand name of
   </td>
  </tr>
  <tr>
   <td>Brand Name
   </td>
   <td>Branded Drug Comp
   </td>
   <td>Brand name of
   </td>
  </tr>
  <tr>
   <td>Brand Name
   </td>
   <td>Branded Drug Form
   </td>
   <td>Brand name of
   </td>
  </tr>
  <tr>
   <td>Brand Name
   </td>
   <td>Ingredient
   </td>
   <td>Brand name of
   </td>
  </tr>
  <tr>
   <td>Brand Name
   </td>
   <td>Quant Branded Drug
   </td>
   <td>Brand name of
   </td>
  </tr>
  <tr>
   <td>Brand Name
   </td>
   <td>Marketed Product
   </td>
   <td>Brand name of
   </td>
  </tr>
  <tr>
   <td>Branded Drug
   </td>
   <td>Brand Name
   </td>
   <td>RxNorm has ing
   </td>
  </tr>
  <tr>
   <td>Branded Drug
   </td>
   <td>Branded Drug Comp
   </td>
   <td>Consists of
   </td>
  </tr>
  <tr>
   <td>Branded Drug
   </td>
   <td>Branded Drug Form
   </td>
   <td>RxNorm is a
   </td>
  </tr>
  <tr>
   <td>Branded Drug
   </td>
   <td>Branded Pack
   </td>
   <td>Contained in
   </td>
  </tr>
  <tr>
   <td>Branded Drug
   </td>
   <td>Clinical Drug
   </td>
   <td>Tradename of
   </td>
  </tr>
  <tr>
   <td>Branded Drug
   </td>
   <td>Clinical Drug Comp
   </td>
   <td>Consists of
   </td>
  </tr>
  <tr>
   <td>Branded Drug
   </td>
   <td>Dose Form
   </td>
   <td>RxNorm has dose form
   </td>
  </tr>
  <tr>
   <td>Branded Drug
   </td>
   <td>Quant Branded Drug
   </td>
   <td>Has quantified form
   </td>
  </tr>
  <tr>
   <td>Branded Drug
   </td>
   <td>Quant Clinical Drug
   </td>
   <td>Tradename of
   </td>
  </tr>
  <tr>
   <td>Branded Drug
   </td>
   <td>Marketed Product
   </td>
   <td>Has marketed form
   </td>
  </tr>
  <tr>
   <td>Branded Drug Comp
   </td>
   <td>Brand Name
   </td>
   <td>RxNorm has ing
   </td>
  </tr>
  <tr>
   <td>Branded Drug Comp
   </td>
   <td>Branded Drug
   </td>
   <td>Constitutes
   </td>
  </tr>
  <tr>
   <td>Branded Drug Comp
   </td>
   <td>Clinical Drug Comp
   </td>
   <td>Tradename of
   </td>
  </tr>
  <tr>
   <td>Branded Drug Comp
   </td>
   <td>Quant Branded Drug
   </td>
   <td>Constitutes
   </td>
  </tr>
  <tr>
   <td>Branded Drug Form
   </td>
   <td>Brand Name
   </td>
   <td>RxNorm has ing
   </td>
  </tr>
  <tr>
   <td>Branded Drug Form
   </td>
   <td>Branded Drug
   </td>
   <td>RxNorm inverse is a
   </td>
  </tr>
  <tr>
   <td>Branded Drug Form
   </td>
   <td>Clinical Drug Form
   </td>
   <td>Tradename of
   </td>
  </tr>
  <tr>
   <td>Branded Drug Form
   </td>
   <td>Dose Form
   </td>
   <td>RxNorm has dose form
   </td>
  </tr>
  <tr>
   <td>Branded Drug Form
   </td>
   <td>Quant Branded Drug
   </td>
   <td>RxNorm inverse is a
   </td>
  </tr>
  <tr>
   <td>Branded Pack
   </td>
   <td>Branded Drug
   </td>
   <td>Contains
   </td>
  </tr>
  <tr>
   <td>Branded Pack
   </td>
   <td>Clinical Drug
   </td>
   <td>Contains
   </td>
  </tr>
  <tr>
   <td>Branded Pack
   </td>
   <td>Clinical Pack
   </td>
   <td>Tradename of
   </td>
  </tr>
  <tr>
   <td>Branded Pack
   </td>
   <td>Dose Form
   </td>
   <td>RxNorm has dose form
   </td>
  </tr>
  <tr>
   <td>Branded Pack
   </td>
   <td>Quant Branded Drug
   </td>
   <td>Contains
   </td>
  </tr>
  <tr>
   <td>Branded Pack
   </td>
   <td>Quant Clinical Drug
   </td>
   <td>Contains
   </td>
  </tr>
  <tr>
   <td>Branded Pack
   </td>
   <td>Marketed Product
   </td>
   <td>Has marketed form
   </td>
  </tr>
  <tr>
   <td>Clinical Drug
   </td>
   <td>Branded Drug
   </td>
   <td>Has tradename
   </td>
  </tr>
  <tr>
   <td>Clinical Drug
   </td>
   <td>Branded Pack
   </td>
   <td>Contained in
   </td>
  </tr>
  <tr>
   <td>Clinical Drug
   </td>
   <td>Clinical Drug Comp
   </td>
   <td>Consists of
   </td>
  </tr>
  <tr>
   <td>Clinical Drug
   </td>
   <td>Clinical Drug Form
   </td>
   <td>RxNorm is a
   </td>
  </tr>
  <tr>
   <td>Clinical Drug
   </td>
   <td>Clinical Pack
   </td>
   <td>Contained in
   </td>
  </tr>
  <tr>
   <td>Clinical Drug
   </td>
   <td>Dose Form
   </td>
   <td>RxNorm has dose form
   </td>
  </tr>
  <tr>
   <td>Clinical Drug
   </td>
   <td>Quant Branded Drug
   </td>
   <td>Has tradename
   </td>
  </tr>
  <tr>
   <td>Clinical Drug
   </td>
   <td>Quant Clinical Drug
   </td>
   <td>Has quantified form
   </td>
  </tr>
  <tr>
   <td>Clinical Drug
   </td>
   <td>Marketed Product
   </td>
   <td>Has marketed form
   </td>
  </tr>
  <tr>
   <td>Clinical Drug
   </td>
   <td>Marketed Product
   </td>
   <td>Contained in
   </td>
  </tr>
  <tr>
   <td>Clinical Drug Comp
   </td>
   <td>Branded Drug
   </td>
   <td>Constitutes
   </td>
  </tr>
  <tr>
   <td>Clinical Drug Comp
   </td>
   <td>Branded Drug Comp
   </td>
   <td>Has tradename
   </td>
  </tr>
  <tr>
   <td>Clinical Drug Comp
   </td>
   <td>Clinical Drug
   </td>
   <td>Constitutes
   </td>
  </tr>
  <tr>
   <td>Clinical Drug Comp
   </td>
   <td>Ingredient
   </td>
   <td>Has precise ing
   </td>
  </tr>
  <tr>
   <td>Clinical Drug Comp
   </td>
   <td>Ingredient
   </td>
   <td>RxNorm has ing
   </td>
  </tr>
  <tr>
   <td>Clinical Drug Comp
   </td>
   <td>Quant Branded Drug
   </td>
   <td>Constitutes
   </td>
  </tr>
  <tr>
   <td>Clinical Drug Comp
   </td>
   <td>Quant Clinical Drug
   </td>
   <td>Constitutes
   </td>
  </tr>
  <tr>
   <td>Clinical Drug Form
   </td>
   <td>Branded Drug Form
   </td>
   <td>Has tradename
   </td>
  </tr>
  <tr>
   <td>Clinical Drug Form
   </td>
   <td>Clinical Drug
   </td>
   <td>RxNorm inverse is a
   </td>
  </tr>
  <tr>
   <td>Clinical Drug Form
   </td>
   <td>Dose Form
   </td>
   <td>RxNorm has dose form
   </td>
  </tr>
  <tr>
   <td>Clinical Drug Form
   </td>
   <td>Ingredient
   </td>
   <td>RxNorm has ing
   </td>
  </tr>
  <tr>
   <td>Clinical Drug Form
   </td>
   <td>Quant Clinical Drug
   </td>
   <td>RxNorm inverse is a
   </td>
  </tr>
  <tr>
   <td>Clinical Pack
   </td>
   <td>Branded Pack
   </td>
   <td>Has tradename
   </td>
  </tr>
  <tr>
   <td>Clinical Pack
   </td>
   <td>Clinical Drug
   </td>
   <td>Contains
   </td>
  </tr>
  <tr>
   <td>Clinical Pack
   </td>
   <td>Dose Form
   </td>
   <td>RxNorm has dose form
   </td>
  </tr>
  <tr>
   <td>Clinical Pack
   </td>
   <td>Quant Clinical Drug
   </td>
   <td>Contains
   </td>
  </tr>
  <tr>
   <td>Clinical Pack
   </td>
   <td>Marketed Product
   </td>
   <td>Has quantified form
   </td>
  </tr>
  <tr>
   <td>Dose Form
   </td>
   <td>Branded Drug
   </td>
   <td>RxNorm dose form of
   </td>
  </tr>
  <tr>
   <td>Dose Form
   </td>
   <td>Branded Drug Form
   </td>
   <td>RxNorm dose form of
   </td>
  </tr>
  <tr>
   <td>Dose Form
   </td>
   <td>Branded Pack
   </td>
   <td>RxNorm dose form of
   </td>
  </tr>
  <tr>
   <td>Dose Form
   </td>
   <td>Clinical Drug
   </td>
   <td>RxNorm dose form of
   </td>
  </tr>
  <tr>
   <td>Dose Form
   </td>
   <td>Clinical Drug Form
   </td>
   <td>RxNorm dose form of
   </td>
  </tr>
  <tr>
   <td>Dose Form
   </td>
   <td>Clinical Pack
   </td>
   <td>RxNorm dose form of
   </td>
  </tr>
  <tr>
   <td>Dose Form
   </td>
   <td>Quant Branded Drug
   </td>
   <td>RxNorm dose form of
   </td>
  </tr>
  <tr>
   <td>Dose Form
   </td>
   <td>Quant Clinical Drug
   </td>
   <td>RxNorm dose form of
   </td>
  </tr>
  <tr>
   <td>Dose Form
   </td>
   <td>Marketed Product
   </td>
   <td>RxNorm dose form of
   </td>
  </tr>
  <tr>
   <td>Ingredient
   </td>
   <td>Brand Name
   </td>
   <td>Has brand name
   </td>
  </tr>
  <tr>
   <td>Ingredient
   </td>
   <td>Clinical Drug Comp
   </td>
   <td>RxNorm ing of
   </td>
  </tr>
  <tr>
   <td>Ingredient
   </td>
   <td>Clinical Drug Form
   </td>
   <td>RxNorm ing of
   </td>
  </tr>
  <tr>
   <td>Marketed Product
   </td>
   <td>Brand Name
   </td>
   <td>Has brand name
   </td>
  </tr>
  <tr>
   <td>Marketed Product
   </td>
   <td>Branded Drug
   </td>
   <td>Marketed form of
   </td>
  </tr>
  <tr>
   <td>Marketed Product
   </td>
   <td>Branded Pack
   </td>
   <td>Marketed form of
   </td>
  </tr>
  <tr>
   <td>Marketed Product
   </td>
   <td>Clinical Drug
   </td>
   <td>Marketed form of
   </td>
  </tr>
  <tr>
   <td>Marketed Product
   </td>
   <td>Clinical Drug
   </td>
   <td>Contains
   </td>
  </tr>
  <tr>
   <td>Marketed Product
   </td>
   <td>Clinical Pack
   </td>
   <td>Marketed form of
   </td>
  </tr>
  <tr>
   <td>Marketed Product
   </td>
   <td>Dose Form
   </td>
   <td>RxNorm has dose form
   </td>
  </tr>
  <tr>
   <td>Marketed Product
   </td>
   <td>Quant Branded Drug
   </td>
   <td>Marketed form of
   </td>
  </tr>
  <tr>
   <td>Marketed Product
   </td>
   <td>Quant Clinical Drug
   </td>
   <td>Contains
   </td>
  </tr>
  <tr>
   <td>Marketed Product
   </td>
   <td>Quant Clinical Drug
   </td>
   <td>Marketed form of
   </td>
  </tr>
  <tr>
   <td>Quant Branded Drug
   </td>
   <td>Brand Name
   </td>
   <td>RxNorm has ing
   </td>
  </tr>
  <tr>
   <td>Quant Branded Drug
   </td>
   <td>Branded Drug
   </td>
   <td>Quantified form of
   </td>
  </tr>
  <tr>
   <td>Quant Branded Drug
   </td>
   <td>Branded Drug Comp
   </td>
   <td>Consists of
   </td>
  </tr>
  <tr>
   <td>Quant Branded Drug
   </td>
   <td>Branded Drug Form
   </td>
   <td>RxNorm is a
   </td>
  </tr>
  <tr>
   <td>Quant Branded Drug
   </td>
   <td>Branded Pack
   </td>
   <td>Contained in
   </td>
  </tr>
  <tr>
   <td>Quant Branded Drug
   </td>
   <td>Clinical Drug
   </td>
   <td>Tradename of
   </td>
  </tr>
  <tr>
   <td>Quant Branded Drug
   </td>
   <td>Clinical Drug Comp
   </td>
   <td>Consists of
   </td>
  </tr>
  <tr>
   <td>Quant Branded Drug
   </td>
   <td>Dose Form
   </td>
   <td>RxNorm has dose form
   </td>
  </tr>
  <tr>
   <td>Quant Branded Drug
   </td>
   <td>Quant Clinical Drug
   </td>
   <td>Tradename of
   </td>
  </tr>
  <tr>
   <td>Quant Branded Drug
   </td>
   <td>Marketed Product
   </td>
   <td>Has marketed form
   </td>
  </tr>
  <tr>
   <td>Quant Clinical Drug
   </td>
   <td>Branded Drug
   </td>
   <td>Has tradename
   </td>
  </tr>
  <tr>
   <td>Quant Clinical Drug
   </td>
   <td>Branded Pack
   </td>
   <td>Contained in
   </td>
  </tr>
  <tr>
   <td>Quant Clinical Drug
   </td>
   <td>Clinical Drug
   </td>
   <td>Quantified form of
   </td>
  </tr>
  <tr>
   <td>Quant Clinical Drug
   </td>
   <td>Clinical Drug Comp
   </td>
   <td>Consists of
   </td>
  </tr>
  <tr>
   <td>Quant Clinical Drug
   </td>
   <td>Clinical Drug Form
   </td>
   <td>RxNorm is a
   </td>
  </tr>
  <tr>
   <td>Quant Clinical Drug
   </td>
   <td>Clinical Pack
   </td>
   <td>Contained in
   </td>
  </tr>
  <tr>
   <td>Quant Clinical Drug
   </td>
   <td>Dose Form
   </td>
   <td>RxNorm has dose form
   </td>
  </tr>
  <tr>
   <td>Quant Clinical Drug
   </td>
   <td>Quant Branded Drug
   </td>
   <td>Has tradename
   </td>
  </tr>
  <tr>
   <td>Quant Clinical Drug
   </td>
   <td>Marketed Product
   </td>
   <td>Has marketed form
   </td>
  </tr>
  <tr>
   <td>Quant Clinical Drug
   </td>
   <td>Marketed Product
   </td>
   <td>Contained in
   </td>
  </tr>
</table>


<ul>

<li>Equivalence relationships between RxNorm and other Drug vocabularies (‘RxNorm - CVX’, ‘RxNorm - DOI’, ‘RxNorm - ETC’, ‘RxNorm - SPL’, ‘NDFRT - RxNorm name’)</li>

<li>Relationships from RxNorm and HemOnc therapeutic regimens</li>
</ul>
<h3><strong>Attribute relationships</strong></h3>


<ul>

<li>Attribute relationships to valid non-standard concepts, like Brand Names and Dose forms.</li>

<li>Equivalence relationships between RxNorm and other vocabularies are defined as 'Source - RxNorm eq'.</li>
</ul>
<p>
The full list of relationships can be found in the <em>concept_relationship</em> table.
</p>