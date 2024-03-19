## **Overview**

The Systematized Nomenclature of Medicine, Clinical Terms (SNOMED-CT) is a standard vocabulary for diseases, symptoms, signs, specimen types, living organisms, procedures (includes diagnostic, surgical, and nursing procedures), chemicals (includes biological chemicals such as enzymes and proteins and compounds used in drug preparations), drugs, anatomy, physiological processes and functions, occupations, and social contexts (e.g., religion and ethnic group).


### **Sources**


#### **SNOMED CT International Edition**

The clinical terminology is owned and maintained by [SNOMED International](https://www.snomed.org/), a not-for-profit association. The U.S. National Library of Medicine (NLM) distributes the SNOMED CT International Edition and derivatives via the UMLS Terminology Services.


#### **SNOMED CT United States Edition**

The U.S. National Library of Medicine (NLM) produces and distributes the [U.S. Edition](https://www.nlm.nih.gov/healthit/snomedct/us_edition.html) of SNOMED CT and derivatives via the UMLS Terminology Services.


#### **SNOMED CT UK Edition**

The SNOMED UK National Release Centre is hosted by NHS England (Information Representation Services) and is responsible for the creation of, and delegated authority to license, the SNOMED CT UK Edition and derivatives as well as developing and maintaining UK-specific content released in the UK Clinical Extension and UK Drug Extension.


#### **Retired modules**

In 2024 SNOMED UK Drug Extension Module was [excluded](https://forums.ohdsi.org/t/announcing-the-retirement-of-snomed-ct-uk-drug-extension/20487) from SNOMED OMOP vocabularies. Concepts that belonged to this module have been deprecated and linked to their duplicates in the dm+d vocabulary. Their concept codes and names have been replaced by placeholders to avoid misuse.

SNOMED specifications and guides are available [here](https://confluence.ihtsdotools.org/display/DOC).


#### **UMLS Metathesaurus**

We use UMLS source files to add synonyms for SNOMED concepts.


### **Transformation**

The procedures for transforming Concepts from the source to the OMOP Standard Vocabularies can be found[ on the OHDSI GitHub](https://github.com/OHDSI/Vocabulary-v5.0/tree/master/SNOMED). 


### **Concept Names**

Concept names are assigned according to the [preferred terms](https://confluence.ihtsdotools.org/display/DOCEG/Preferred+Term) provided by the source. As preferred terms may vary for different SNOMED modules we consider them in the following precedence: SNOMED International Edition, then US Edition, then UK Edition.

A fully specified name with its semantic tag is put into synonyms.


### **Concept Code**

Concept codes are assigned according to the [conceptid](https://confluence.ihtsdotools.org/pages/viewpage.action?pageId=28739263) field provided by the source.


### **Standard Concepts**



* By default all valid concepts in Condition, Device, Language, Meas Value, Meas Value Operator, Measurement, Observation, Procedure, Relationship, Route, Spec Anatomic Site, and Specimen are standard.
* By default all concepts in Drug, Gender, Metadata, Provider, Race, Type Concept, Unit, and Visit are non-standard as in OMOP there are other standard vocabularies for these domains.
* Concepts that belong to the Location concept class and carry the semantics of countries remain standard in the Geography domain. Other Location concepts are non-standard.
* Concepts that belong to the Social Context concept class and carry the semantics of relationships, religion, and occupation remain standard. Other Social Context concepts are non-standard.
* Concepts that belong to Attribute, Physical Force, and Physical Object (except concepts in the Device domain) are non-standard.
* Concepts that are mapped not to themselves become non-standard.


### **Domains**

Domains of concepts are assigned according to the concept semantics.

A list of domains presented in SNOMED is following:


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



### **Concept Classes**

Concept classes are assigned according to the [semantic tags](https://confluence.ihtsdotools.org/display/DOCEG/Semantic+Tag) provided by the source in the fully specified concept names.

A list of concept classes presented in SNOMED is presented below:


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


**Concept Relationships**


### **Attribute relationships**

This type of relationship is created in OMOP following SNOMED [attributes](https://confluence.ihtsdotools.org/display/DOCEG/Attributes). A combination of an [attribute name](https://confluence.ihtsdotools.org/display/DOCGLOSS/attribute+name) and an [attribute value](https://confluence.ihtsdotools.org/display/DOCGLOSS/attribute+value) is used to specify a defining characteristic of a concept. Depending on the nature of the concept, they may include etiology, topography, method, etc., e.g.:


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


A full list of attribute relationships can be found in the concept_relationship table. Note that the SNOMED source provides attributes that are used to create direct relationships. Reverse relationships are OMOP-created. 


### **Replacement relationships**

According to the [SNOMED logic of concept inactivation](https://confluence.ihtsdotools.org/display/DOCEG/Concept+Inactivation), the reason for inactivation must be mentioned in the source file. Whenever possible, the inactivated concept should be linked to another active concept using the following replacement relationships:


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


Concepts with active replacement links are considered upgraded (invalid_reason = ‘U’).


### **Hierarchy**

In OMOP we create the internal SNOMED hierarchy using ‘Is a’ attribute relationships provided by the source.

At the same time, as SNOMED is considered standard vocabulary for the Condition, Observation, Procedure, and Measurement domains, other vocabularies are embedded into the hierarchy of SNOMED using OMOP-created ‘Is a’ relationships.


### **Mapping**



* Standard SNOMED concepts map to themselves.
* Despite SNOMED being considered a standard vocabulary for the _Measurement _domain in case of a full semantic match mapping from SNOMED to LOINC is created.
* Concepts such as concepts with the semantics of allergies, personal history, and pre-coordinated measurement results are mapped to standard concept + value:
* Pre-coordinated concepts that represent the results of evaluation procedures are split and mapped to Measurements and their value. Concepts that cannot be properly mapped remain standard concepts in the Measurement domain.
* Concepts that carry the semantics of personal history are split and mapped to ‘History of event’ and the respective event as value.
* Concepts that carry the semantics of allergies are mapped to ‘Allergic disposition’ and allergen in a post-coordinated way.
* Concepts that belong to the _Race_, _Gender_, _Unit, _and _Provider _domains are mapped to standard concepts in the respective domains.
* Concepts in the _Drug _domain are mapped to standard vocabularies for the _Drug _domain. In OMOP we use both UMLS sources for mapping from SNOMED to RxNorm, and manual mapping.
* Concepts that belong to the _Observable Entity_ concept class are mapped to the concepts in the _Staging/Scales_ concept class in case of a full semantic match.
* Concepts that carry the semantics of secondary neoplasms are mapped to _Cancer Modifier_ vocabulary.
* Concepts that belong to _Observable Entity_ and _Procedure_ concept classes in most cases represented semantic duplicates in the Measurement domain. According to SNOMED official documentation, the deduplication of Measurements should be performed towards Observable Entities as these concepts are supposed to represent the result of the evaluation procedure. However, we noticed that currently, most measurements in the _Observable Entity_ concept class belong to the UK Clinical Extension Module and their hierarchy is much less complete than the hierarchy of Procedures. In such cases, we have built ‘Maps to’ relationships in the opposite direction: from _Observable Entities_ to _Procedures_. If _Observable Entity_ concepts belong to SNOMED CT Core Module they remain standard with the duplicative Procedure concepts mapped to them.
* In OMOP, we create ‘Maps to’ relationships following the replacement relationships. Whether a concept has multiple replacement relationships with different target concepts, we consider the replacement relationship with the highest precedence: 'Concept replaced by' then ‘Concept same_as to' then 'Concept alt_to to' then 'Concept was_a to'.


### **Equivalent and categorical relationships**

A range of relationships exist that provide semantic links from SNOMED to other vocabularies. Unlike ‘Maps to’, these relationships do not indicate a full semantic match and should be used only for reference: 


<table>
  <tr>
   <td>relationship_id
   </td>
   <td>relationship_name (source)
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
