# CPT4


## Overview

CPT4 is a coding system for the reimbursement of ambulatory services in the US healthcare system provided by physicians. It represents Level I of the [HCPCS](https://github.com/OHDSI/Vocabulary-v5.0/wiki/Vocab.-HCPCS) system. _Note_: CPT4 is called Common Procedural Terminology, but it does not only contain medical procedures. CPT4 is copyright by the [American Medical Association](https://www.ama-assn.org/practice-management/cpt). Therefore CPT4 is licensed content and cannot be provided directly. The OHDSI vocabulary download contains only bare codes and relationships to actual OHDSI concepts. All additional information can only be retrieved by download using a UMLS account. For this purpose, a Java tool and respective instructions are provided within the vocabulary download.


### **Sources**

All CPT4 codes are sourced from the [NLM](https://www.nlm.nih.gov/research/umls/licensedcontent/umlsknowledgesources.html), as are maps from MeSH and relationships to LOINC. Relationships to SNOMED, such as ‘CPT-4 to SNOMED equivalent’, ‘CPT-4 to SNOMED category’, are sourced from UMLS Metathesaurus files.


### **Transformation**

The procedures for transforming Concepts from the source to the OMOP Standard Vocabularies can be found[ on the OHDSI GitHub](https://github.com/OHDSI/Vocabulary-v5.0/tree/master/CPT4).


### **Concept Names**

All Concepts are assigned the longest of all available names whereas their Short Descriptions are stored as Synonyms.


### **Concept Code**

All CPT4 codes are five-digits and can be either numeric or alphanumeric, depending on the category. Category I codes consist of 5 digits and Category II codes of 4 digits and a letter. Hierarchy entries come as a 7 digit code with a '10' as prefix. Modifier codes are two-digits.


### **Standard Concepts**

By default, all CPT4 codes are standard, but in case of full semantic match they are mapped to Standard concepts in the respective domains, and become non-standard.

CPT4 section or subsection heading codes (CPT4 Hierarchy Concepts) are Classification Concepts.


### **Domains**

Domains of CPT4 are currently assigned according to [specific patterns](https://github.com/OHDSI/Vocabulary-v5.0/blob/92c0e60f5290ce6877f32abc66bb96fa77ed3559/CPT4/load_stage.sql#L439), defined with help of [regex expressions](https://github.com/OHDSI/Vocabulary-v5.0/blob/c5dbd91e10988e63d9c912016e147b9e478e754b/CPT4/load_stage.sql#L439), and [according to the domains](https://github.com/OHDSI/Vocabulary-v5.0/blob/c5dbd91e10988e63d9c912016e147b9e478e754b/CPT4/load_stage.sql#L608) of target standard concepts that the respective CPT4 concepts are mapped to. The latter approach has higher priority due to its accuracy. 


<table>
  <tr>
   <td>
    <strong>Domain</strong>
   </td>
  </tr>
  <tr>
   <td>
    Procedure
   </td>
  </tr>
  <tr>
   <td>
    Measurement
   </td>
  </tr>
  <tr>
   <td>
    Observation
   </td>
  </tr>
  <tr>
   <td>
    Visit
   </td>
  </tr>
  <tr>
   <td>
    Drug
   </td>
  </tr>
  <tr>
   <td>
    Device
   </td>
  </tr>
  <tr>
   <td>
    Spec Anatomic Site
   </td>
  </tr>
</table>



### **Concept Classes**

Concepts are assigned a respective Concept Class as follows:


<table>
  <tr>
   <td><strong>Source</strong>
   </td>
   <td><strong>Concept Class</strong>
   </td>
  </tr>
  <tr>
   <td>
    CPT4 codes
   </td>
   <td>
    CPT4
   </td>
  </tr>
  <tr>
   <td>CPT4 modifiers
   </td>
   <td>CPT4 Modifier
   </td>
  </tr>
  <tr>
   <td>CPT4 section and subsection headings
   </td>
   <td>CPT4 Hierarchy
   </td>
  </tr>
  <tr>
   <td>CPT4 Place of Service
   </td>
   <td>Visit
   </td>
  </tr>
</table>



### **Concept Relationships**

Relationships are defined as following:


#### Internal CPT4 relationships



1. There are “Is a” relationships from CPT4 Concepts and CPT4 Modifier Concepts to CPT4 Hierarchy Concepts


2. There are “Is a” relationships amongst CPT4 Hierarchy Concepts


3. There are “Is a” relationships between CPT4 Concepts that refer to other CPT4 Concepts. There are only a few relationships of this kind.

#### CPT4 to LOINC relationships

These relationships are defined as “CPT4 - LOINC eq” for various pathology and laboratory procedures. They were created by OHDSI and currently are not supported.


#### CPT4 to SNOMED relationships

These relationships are defined as “CPT4 - SNOMED cat” and “CPT4 - SNOMED eq” for categorical (“uphill”) and equivalent relationships. These relationships are sourced from UMLS Metathesaurus and should be used only as reference.


#### Maps

By default, all valid CPT4 codes are Standard Concepts and therefore map to themselves. However, in case of full semantic match they are mapped to Standard concepts in the respective domains.


#### CPT4 to RxNorm/CVX map

In CPT4, only vaccination procedures are recorded in sufficient detail so that the administered drug can be inferred. Other drug-related procedures, such as chemotherapies, are only mentioned as general procedures, without any specific drug product. The vaccine concepts lie between concept_codes _90281_ and _90749_. They are also descendants of the CPT4 hierarchical term _1012602_ “Vaccines, Toxoids”.

One CPT4 vaccination code is mapped to RxNorm if it corresponds to one exact valid Drug Product in RxNorm.

The cases when CPT4 vaccine codes can’t be unambiguously mapped to RxNorm are provided below:



* More than one vaccine used for immunization against infections, but CPT4 does not distinguish them, e.g.:

<table>
  <tr>
   <td>
concept_code
   </td>
   <td>concept_name
   </td>
  </tr>
  <tr>
   <td>90707
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/2213466">Measles, mumps and rubella virus vaccine (MMR), live, for subcutaneous use</a>
   </td>
  </tr>
</table>


* Influenza A viruses are very adaptable, and each year a new product is developed by the pharmaceutical industry for use during flu season. Therefore, the same CPT4 Concept may be mapped to different drugs depending on the year.
* Some CPT4 concepts are attributable to the historical vaccines that are no longer approved by FDA and no longer have a corresponding RxNorm code.
* Some vaccines against COVID-19 are not assigned RxNorm codes yet.

In these cases, we perform mapping to standard CVX codes.

#### CPT4 to Visit relationships
OMOP-created relationship ‘Has associated visit’ (relationship_id = ‘Has asso visit’) is intended to link CPT4 concepts with the semantics of visit, and the corresponding concepts in the Visit domain. ETL may use these relationships if transformation logic requires such precision to create visits from procedure codes.

### **Hierarchy**

CPT4 has a well-organized internal hierarchy of concepts. Meanwhile, CPT4 also contributes to the hierarchies of the Procedure, Measurement and Observation Domains. SNOMED/OMOP Extension provides the higher hierarchical concepts, while CPT4 are connected as descendants all the way down to leaf nodes. Hierarchical relationships between CPT4 and SNOMED/OMOP Extension are manually created.


### **Instructions for ETL**
