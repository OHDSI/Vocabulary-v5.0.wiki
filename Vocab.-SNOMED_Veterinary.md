<h1><strong>SNOMED CT Veterinary Extension</strong></h1>


<h2><strong>Overview</strong></h2>


<p>
SNOMED CT Veterinary Extension is an extension to SNOMED CT that provides content of veterinary importance and terms veterinarians use.
</p>
<h3><strong>Sources</strong></h3>


<p>
SNOMED CT Veterinary Extension is maintained by the <a href="https://vtsl.vetmed.vt.edu/extension/">Veterinary Terminology Services Laboratory (VTSL)</a> at Virginia-Maryland College of Veterinary Medicine.
</p>
<h3><strong>Transformation</strong></h3>


<p>
The procedures for transforming Concepts from the source to the OMOP Standard Vocabularies can be found <a href="https://github.com/OHDSI/Vocabulary-v5.0/tree/master/SNOMED%20Veterinary">on the OHDSI GitHub</a>. 
</p>
<p>
<strong>Concept Names</strong>
</p>
<p>
Concept names are assigned according to the <em>preferred terms</em> provided by the source.
</p>
<h3><strong>Concept Code</strong></h3>


<p>
Concept codes are assigned according to the <em>conceptid </em>field provided by the source.
</p>
<h3><strong>Standard Concepts</strong></h3>


<ul>

<li>By default all valid concepts in Condition, Device, Measurement, Observation, Procedure, Spec Anatomic Site, and Specimen domains are Standard.</li>

<li>By default all valid concepts that belong to the Metadata and Drug domains are non-Standard.</li>
</ul>
<h3><strong>Domains</strong></h3>


<p>
Domains of concepts are assigned according to the concept semantics. A list of domains presented in SNOMED Veterinary is following:
</p>

<table>
  <tr>
   <td>Condition
   </td>
  </tr>
  <tr>
   <td>Device
   </td>
  </tr>
  <tr>
   <td>Drug
   </td>
  </tr>
  <tr>
   <td>Measurement
   </td>
  </tr>
  <tr>
   <td>Metadata
   </td>
  </tr>
  <tr>
   <td>Observation
   </td>
  </tr>
  <tr>
   <td>Procedure
   </td>
  </tr>
  <tr>
   <td>Spec Anatomic Site
   </td>
  </tr>
  <tr>
   <td>Specimen
   </td>
  </tr>
</table>


<h3><strong>Concept Classes</strong></h3>


<p>
Concept classes are assigned according to the semantic tags provided by the source in the fully specified concept names.
</p>
<p>
A list of concept classes presented in SNOMED is presented below:
</p>

<table>
  <tr>
   <td>Attribute
   </td>
  </tr>
  <tr>
   <td>Body Structure
   </td>
  </tr>
  <tr>
   <td>Clinical Finding
   </td>
  </tr>
  <tr>
   <td>Event
   </td>
  </tr>
  <tr>
   <td>Life circumstance
   </td>
  </tr>
  <tr>
   <td>Location
   </td>
  </tr>
  <tr>
   <td>Model Comp
   </td>
  </tr>
  <tr>
   <td>Morph Abnormality
   </td>
  </tr>
  <tr>
   <td>Navi Concept
   </td>
  </tr>
  <tr>
   <td>Observable Entity
   </td>
  </tr>
  <tr>
   <td>Organism
   </td>
  </tr>
  <tr>
   <td>Physical Object
   </td>
  </tr>
  <tr>
   <td>Procedure
   </td>
  </tr>
  <tr>
   <td>Qualifier Value
   </td>
  </tr>
  <tr>
   <td>Social Context
   </td>
  </tr>
  <tr>
   <td>Specimen
   </td>
  </tr>
  <tr>
   <td>Substance
   </td>
  </tr>
</table>


<h2><strong>Concept Relationships</strong></h2>


<p>
A wide spectrum of relationships links concepts within the SNOMED CT Veterinary Extension and between SNOMED Veterinary and SNOMED CT. Below we describe the main groups of the relationships.
</p>
<h3><strong>Attribute relationships</strong></h3>


<p>
This type of relationship is created in OMOP following SNOMED <a href="https://confluence.ihtsdotools.org/display/DOCEG/Attributes">attributes</a>. A combination of an <a href="https://confluence.ihtsdotools.org/display/DOCGLOSS/attribute+name">attribute name</a> and an <a href="https://confluence.ihtsdotools.org/display/DOCGLOSS/attribute+value">attribute value</a> is used to specify a defining characteristic of a concept. Depending on the nature of the concept, they may include etiology, topography, method, etc., e.g.:
</p>

<table>
  <tr>
   <td><strong>source concept</strong>
   </td>
   <td><strong>relationship_id</strong>
   </td>
   <td><strong>target concept</strong>
   </td>
  </tr>
  <tr>
   <td rowspan="2" >42600140, <a href="https://athena.ohdsi.org/search-terms/terms/42600140">Adenoma of bronchus</a>
   </td>
   <td>Has associated morphology
   </td>
   <td>4266171, <a href="https://athena.ohdsi.org/search-terms/terms/4266171">Benign adenomatous neoplasm - category</a>
   </td>
  </tr>
  <tr>
   <td>Has finding site
   </td>
   <td>4317407, <a href="https://athena.ohdsi.org/search-terms/terms/4317407">Bronchial structure</a> 
   </td>
  </tr>
</table>


<p>
A full list of attribute relationships can be found in the concept_relationship table. Note that the SNOMED Veterinary source provides attributes used to create direct relationships. Reverse relationships are OMOP-created. 
</p>
<h3><strong>Replacement relationships</strong></h3>


<p>
According to the <a href="https://confluence.ihtsdotools.org/display/DOCEG/Concept+Inactivation">SNOMED logic of concept inactivation</a>, the reason for inactivation must be mentioned in the source file. Whenever possible, the inactivated concept should be linked to another active concept using the following replacement relationships:
</p>

<table>
  <tr>
   <td><strong>association type</strong>
   </td>
   <td><strong>relationship_id</strong>
   </td>
   <td><strong>description</strong>
   </td>
  </tr>
  <tr>
   <td>Replaced by
   </td>
   <td>Concept replaced by
   </td>
   <td>This relationship is used for a single replacement concept that is semantically similar to or more general than the inactivated concept
   </td>
  </tr>
  <tr>
   <td>Same as
   </td>
   <td>Concept same_as to
   </td>
   <td>The concept has been made inactive because it has the same meaning as another concept
   </td>
  </tr>
  <tr>
   <td>Alternative
   </td>
   <td>Concept alt_to
   </td>
   <td>The concept has been inactivated due to changes in the Editorial policy, e.g. branded products were considered out of scope for SNOMED CT, an Alternative would be the generic product.
   </td>
  </tr>
  <tr>
   <td>Was_a
   </td>
   <td>Concept was_a to
   </td>
   <td>A historical type of relationship that was used for “Limited” inactivation reason. No longer in use for new content inactivations as of the July 2018 release.
   </td>
  </tr>
  <tr>
   <td>Possibly equivalent to 
   </td>
   <td>Concept poss_eq to
   </td>
   <td>This type of relationship is assigned to the concepts with “Ambiguous” inactivation reason. Unlike other replacement relationships, ‘Concept poss_eq to’ may not lead to a single and unambiguously synonymous target concept. According to the SNOMED logic, “every effort should be made to identify <strong>all</strong> of the clinically useful "POSSIBLY_EQUIVALENT_TO" target concepts, which should be semantically as close as possible to the meaning of the inactivated concept.”
<p>
Since 2022 ‘Concept poss_eq to’ is no longer considered a replacement relationship in OMOP.
   </td>
  </tr>
</table>


<p>
Concepts with active replacement links are considered upgraded (invalid_reason = ‘U’).
</p>
<h3><strong>Hierarchy</strong></h3>


<p>
SNOMED CT Veterinary Extension is embedded in the SNOMED CT hierarchy using ‘Is a’ attribute relationships provided by the source.
</p>