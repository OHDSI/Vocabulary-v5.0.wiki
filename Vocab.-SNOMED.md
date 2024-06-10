<h1><strong>SNOMED CT</strong></h1>


<h2><strong>Overview</strong></h2>


<p>
The Systematized Nomenclature of Medicine, Clinical Terms (SNOMED-CT) is a systematically organized computer-processable collection of medical terms providing codes, terms, synonyms, and definitions used in clinical documentation and reporting. The primary purpose of SNOMED CT is to encode the meanings that are used in health information and to support the effective clinical recording of data to improve patient care. SNOMED CT provides the core general terminology for electronic health records. SNOMED CT comprehensive coverage includes clinical findings, symptoms, diagnoses, procedures, body structures, organisms and other etiologies, substances, pharmaceuticals, devices, and specimens.
</p>
<h2><strong>Sources</strong></h2>


<h4><strong>SNOMED CT International Edition</strong></h4>


<p>
The clinical terminology is owned and maintained by <a href="https://www.snomed.org/">SNOMED International</a>, a not-for-profit association. The U.S. National Library of Medicine (NLM) distributes the SNOMED CT International Edition and derivatives via the UMLS Terminology Services.
</p>
<h4><strong>SNOMED CT United States Edition</strong></h4>


<p>
The U.S. National Library of Medicine (NLM) produces and distributes the <a href="https://www.nlm.nih.gov/healthit/snomedct/us_edition.html">U.S. Edition</a> of SNOMED CT and derivatives via the UMLS Terminology Services.
</p>
<h4><strong>SNOMED CT UK Edition</strong></h4>


<p>
The SNOMED UK National Release Centre is hosted by NHS England (Information Representation Services) and is responsible for the creation of, and delegated authority to license, the SNOMED CT UK Edition and derivatives as well as developing and maintaining UK-specific content released in the UK Clinical Extension and UK Drug Extension.
</p>
<h4><strong>Retired modules</strong></h4>


<p>
In 2024 SNOMED UK Drug Extension Module was <a href="https://forums.ohdsi.org/t/announcing-the-retirement-of-snomed-ct-uk-drug-extension/20487">excluded</a> from SNOMED OMOP vocabularies. Concepts that belonged to this module have been deprecated and linked to their duplicates in the dm+d vocabulary. Their concept codes and names have been replaced by placeholders (Retired SNOMED UK Drug extension concept, do not use, use concept indicated by the CONCEPT_RELATIONSHIP table, if any) to avoid misuse.
</p>
<p>
SNOMED specifications and guides are available <a href="https://confluence.ihtsdotools.org/display/DOC">here</a>.
</p>
<h4><strong>UMLS Metathesaurus</strong></h4>


<p>
We use UMLS source files to add synonyms for SNOMED concepts.
</p>
<h3><strong>Transformation </strong></h3>


<p>
The procedures for transforming Concepts from the source to the OMOP Standard Vocabularies can be found<a href="https://github.com/OHDSI/Vocabulary-v5.0/tree/master/SNOMED"> on the OHDSI GitHub</a>. 
</p>
<h2><strong>Concept Names</strong></h2>


<p>
Concept names are assigned according to the <a href="https://confluence.ihtsdotools.org/display/DOCEG/Preferred+Term">preferred terms</a> provided by the source. As preferred terms may vary for different SNOMED modules we consider them in the following precedence: SNOMED International Edition, then US Edition, then UK Edition.
</p>
<p>
A fully specified name with its semantic tag is put into synonyms.
</p>
<h2><strong>Concept Code</strong></h2>


<p>
Concept codes are assigned according to the <a href="https://confluence.ihtsdotools.org/pages/viewpage.action?pageId=28739263">conceptid</a> field provided by the source.
</p>
<h3><strong>Standard Concepts</strong></h3>


<ul>

<li>By default all valid concepts in Condition, Device, Language, Meas Value, Meas Value Operator, Measurement, Observation, Procedure, Relationship, Route, Spec Anatomic Site, and Specimen are standard.

<li>By default all concepts in Drug, Gender, Metadata, Provider, Race, Type Concept, Unit, and Visit are non-standard as in OMOP there are other standard vocabularies for these domains.

<li>Concepts that belong to the Location concept class and carry the semantics of countries remain standard in the Geography domain. Other Location concepts are non-standard.

<li>Concepts that belong to the Social Context concept class and carry the semantics of relationships, religion, and occupation remain standard. Other Social Context concepts are non-standard.

<li>Concepts that belong to Attribute, Physical Force, and Physical Object (except concepts in the Device domain) are non-standard.

<li>Concepts that are mapped not to themselves become non-standard.
</li>
</ul>
<h2><strong>Domains</strong></h2>


<p>
Domains of concepts are assigned according to the following algorithm: 

<li> Assignment according to Concept Class ('Disorder' is a Condition, 'Procedure' is a Procedure, etc.)
<li> Assignment according to manual 'peaks' (peak is an origin concept for a SNOMED branch. All the descendants inherit the domain of the peak concept)
<li> Assignment according to attributes (eg. Ingredients of drugs belong to the Drug domain)
<li> Manual domain assignment

</li>
</p>
<p>

A list of domains presented in SNOMED is following:
</p>

<table>
  <tr>
   <td><strong>Domain</strong>
   </td>
  </tr>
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
   <td>Gender
   </td>
  </tr>
  <tr>
   <td>Geography
   </td>
  </tr>
  <tr>
   <td>Language
   </td>
  </tr>
  <tr>
   <td>Measurement
   </td>
  </tr>
  <tr>
   <td>Meas Value
   </td>
  </tr>
  <tr>
   <td>Meas Value Operator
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
   <td>Provider
   </td>
  </tr>
  <tr>
   <td>Race
   </td>
  </tr>
  <tr>
   <td>Relationship
   </td>
  </tr>
  <tr>
   <td>Route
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
  <tr>
   <td>Type Concept
   </td>
  </tr>
  <tr>
   <td>Unit
   </td>
  </tr>
  <tr>
   <td>Visit
   </td>
  </tr>
</table>


<h2><strong>Concept Classes</strong></h2>


<p>
Concept classes are assigned according to the <a href="https://confluence.ihtsdotools.org/display/DOCEG/Semantic+Tag">semantic tags</a> provided by the source in the fully specified concept names.
</p>
<p>
A list of concept classes presented in SNOMED is presented below:
</p>

<table>
  <tr>
   <td><strong>Concept class</strong>
   </td>
  </tr>
  <tr>
   <td>Admin Concept
   </td>
  </tr>
  <tr>
   <td>Attribute
   </td>
  </tr>
  <tr>
   <td>Biological Function
   </td>
  </tr>
  <tr>
   <td>Body Structure
   </td>
  </tr>
  <tr>
   <td>Clinical Drug
   </td>
  </tr>
  <tr>
   <td>Clinical Drug Form
   </td>
  </tr>
  <tr>
   <td>Clinical Finding
   </td>
  </tr>
  <tr>
   <td>Context-dependent
   </td>
  </tr>
  <tr>
   <td>Disorder
   </td>
  </tr>
  <tr>
   <td>Disposition
   </td>
  </tr>
  <tr>
   <td>Dose Form
   </td>
  </tr>
  <tr>
   <td>Event
   </td>
  </tr>
  <tr>
   <td>Inactive Concept
   </td>
  </tr>
  <tr>
   <td>Linkage Assertion
   </td>
  </tr>
  <tr>
   <td>Linkage Concept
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
   <td>Namespace Concept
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
   <td>Patient Status
   </td>
  </tr>
  <tr>
   <td>Pharma/Biol Product
   </td>
  </tr>
  <tr>
   <td>Physical Force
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
   <td>Record Artifact
   </td>
  </tr>
  <tr>
   <td>Social Context
   </td>
  </tr>
  <tr>
   <td>Special Concept
   </td>
  </tr>
  <tr>
   <td>Specimen
   </td>
  </tr>
  <tr>
   <td>Staging / Scales
   </td>
  </tr>
  <tr>
   <td>Substance
   </td>
  </tr>
</table>


<p>
<h2><strong>Concept Relationships</strong></h2>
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
   <td rowspan="3" >80146002, <a href="https://athena.ohdsi.org/search-terms/terms/4198190">Appendectomy</a>
   </td>
   <td>Has method
   </td>
   <td>129304002, <a href="https://athena.ohdsi.org/search-terms/terms/4044525">Excision - action</a>
   </td>
  </tr>
  <tr>
   <td>Has direct procedure site
   </td>
   <td>66754008, <a href="https://athena.ohdsi.org/search-terms/terms/4283683">Appendix structure</a> 
   </td>
  </tr>
  <tr>
   <td>Occurs before
   </td>
   <td>446324006, <a href="https://athena.ohdsi.org/search-terms/terms/40487381">Dehiscence of appendicectomy wound</a>
   </td>
  </tr>
</table>


<p>
A full list of attribute relationships can be found in the concept_relationship table. Note that the SNOMED source provides attributes that are used to create direct relationships. Reverse relationships are OMOP-created. 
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
In OMOP we create the internal SNOMED hierarchy using ‘Is a’ attribute relationships provided by the source.
</p>
<p>
At the same time, as SNOMED is considered standard vocabulary for the Condition, Observation, Procedure, and Measurement domains, other vocabularies are embedded into the hierarchy of SNOMED using OMOP-created ‘Is a’ relationships.
</p>
<h3><strong>Mapping</strong></h3>
<p>
Mapping rules are subject to change constantly, please follow the discussions on the <a href="https://forums.ohdsi.org/">OHDSI Forum</a> and OHDSI Vocabulary working group (a subgroup of the CDM WG) for the most recent information.
</p>
<ul>

<li>Standard SNOMED concepts map to themselves.

<li>Despite SNOMED being considered a standard vocabulary for the Measurement domain in case of a full semantic match mapping from SNOMED to LOINC is created.

<li>Concepts such as concepts with the semantics of allergies, personal history, and pre-coordinated measurement results are mapped to standard concept + value.

<li>Concepts that belong to the Race, Gender, Unit, and Provider domains are mapped to standard concepts in the respective domains.

<li>Concepts in the Drug domain are mapped to standard vocabularies for the Drug domain. In OMOP we use both UMLS sources for mapping from SNOMED to RxNorm, and manual mapping.

<li>Concepts that belong to the Observable Entity concept class are mapped to the concepts in the Staging/Scales concept class in case of a full semantic match.

<li>Concepts that carry the semantics of secondary neoplasms are mapped to Cancer Modifier vocabulary.

<li>Concepts that belong to Observable Entity and Procedure concept classes in most cases represented semantic duplicates in the Measurement domain. According to SNOMED official documentation, the deduplication of Measurements should be performed towards Observable Entities as these concepts are supposed to represent the result of the evaluation procedure. However, we noticed that currently, most measurements in the Observable Entity concept class belong to the UK Clinical Extension Module and their hierarchy is much less complete than the hierarchy of Procedures. In such cases, we have built ‘Maps to’ relationships in the opposite direction: from Observable Entities to Procedures. If Observable Entity concepts belong to SNOMED CT Core Module they remain standard with the duplicative Procedure concepts mapped to them.

<li>In OMOP, we create ‘Maps to’ relationships following the replacement relationships. Whether a concept has multiple replacement relationships with different target concepts, we consider the replacement relationship with the highest precedence: 'Concept replaced by' then ‘Concept same_as to' then 'Concept alt_to to' then 'Concept was_a to'.
</li>
</ul>
<h3><strong>Equivalent and categorical relationships</strong></h3>


<p>
A range of relationships exist that provide semantic links from SNOMED to other vocabularies. Unlike ‘Maps to’, these relationships do not indicate a full semantic match and should be used only for reference: 
</p>

<table>
  <tr>
   <td><strong>relationship_id<strong>
   </td>
   <td><strong>relationship_name (source)<strong>
   </td>
  </tr>
  <tr>
   <td>SNOMED - ATC eq
   </td>
   <td>SNOMED to ATC equivalent (RxNorm)
   </td>
  </tr>
  <tr>
   <td>SNOMED - CPT4 eq
   </td>
   <td>SNOMED to CPT-4 equivalent (OMOP)
   </td>
  </tr>
  <tr>
   <td>SNOMED cat - CPT4
   </td>
   <td>SNOMED category to CPT-4 (OMOP)
   </td>
  </tr>
  <tr>
   <td>SNOMED - HOI
   </td>
   <td>SNOMED contained in HOI (OMOP)
   </td>
  </tr>
  <tr>
   <td>SNOMED - MedDRA eq
   </td>
   <td>SNOMED to MedDRA equivalent (OMOP)
   </td>
  </tr>
  <tr>
   <td>SNOMED - NDFRT eq
   </td>
   <td>SNOMED to NDF-RT equivalent (RxNorm)
   </td>
  </tr>
  <tr>
   <td>SNOMED - RxNorm eq
   </td>
   <td>SNOMED to RxNorm equivalent (RxNorm)
   </td>
  </tr>
  <tr>
   <td>SNOMED - VA Class eq
   </td>
   <td>SNOMED to VA Class equivalent (RxNorm)
   </td>
  </tr>
  <tr>
   <td>SNOMED - ind/CI
   </td>
   <td>SNOMED to Indication/Contra-indication
   </td>
  </tr>
</table>


<p>
 
</p>