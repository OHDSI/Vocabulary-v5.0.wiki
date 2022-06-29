# **Cancer Modifier: Staging/Grading Concept Class**


## **Overview**

The Staging/Grading Concept Class was designed as part of the Cancer Modifier Vocabulary and was primarily developed to represent facts of staging related parameters and grading attributes of each cancer.

We grouped the concepts into the class based on their common logic nature: the entities similar to each other because they are approximations / derivations from other more precise and frequently captured as narratives parameters(grouped by their collinearity): number, size, invasion depth, cell appearance and histoarchitecture, cellularity . 

Also, the class has concepts to reflect the staging parameters as narratives. Concept_class entities may be used to capture the response to treatment.


### **Sources**

The source data came from the same repositories as described in Cancer Modifier general chapter.


### **Transformation**

The procedures for transforming Concepts from the source to the OMOP Standard Vocabularies can be found[ on the OHDSI GitHub](https://github.com/OHDSI/Vocabulary-v5.0/tree/master/Cancer%20Modifier). 


### **Concept Names**

Concept names are constructed as combinations of several data attributes retrieved by source name parising with deduplication and alignment through look-up tables.

The examples are listed below


<table>
  <tr>
   <td><strong>Concept Name </strong>
   </td>
   <td><strong>Attribute1 
(staging system</strong>
   </td>
   <td><strong>Attribute2 (system version)</strong>
   </td>
   <td><strong>Attribute2 (prefix)</strong>
   </td>
   <td><strong>Attribute3 
(aka suffix∓postfix)</strong>
   </td>
   <td><strong>Attribute4
(staging parameter)</strong>
   </td>
  </tr>
  <tr>
   <td>AJCC/UICC 6th clinical T2a Category
   </td>
   <td>AJCC/UICC
   </td>
   <td>6th 
   </td>
   <td>clinical 
   </td>
   <td>T2a 
   </td>
   <td>Category
   </td>
  </tr>
  <tr>
   <td>CHOI: complete response
   </td>
   <td>CHOI
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>complete response
   </td>
  </tr>
  <tr>
   <td>Pathological Gleason Score 4+3
   </td>
   <td>Gleason 
   </td>
   <td>
   </td>
   <td>Pathological 
   </td>
   <td>4+3
   </td>
   <td>Score 
   </td>
  </tr>
</table>



### **Concept Code**

Staging/Grading concept codes are built in the same fashion as thier names.

In general, they atomic attributes of ocnept codes are concatenated by ‘-’ symbol to delineate every meaningful  “particle” of the name. The ‘_’ symbol is used to separate the version of the staging system.


<table>
  <tr>
   <td><strong>Concept Code</strong>
   </td>
   <td><strong>Attribute1 
(staging system</strong>
   </td>
   <td><strong>Attribute2 (system version)</strong>
   </td>
   <td><strong>Attribute2 (prefix)</strong>
   </td>
   <td><strong>Attribute3 
(aka suffix∓postfix)</strong>
   </td>
   <td><strong>Attribute4 
(staging parameter)</strong>
   </td>
  </tr>
  <tr>
   <td>	c-6th_AJCC/UICC-T2a
   </td>
   <td>AJCC/UICC
   </td>
   <td>6th 
   </td>
   <td>c
   </td>
   <td>T2a 
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>	CHOI-CR
   </td>
   <td>CHOI
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>CR
   </td>
  </tr>
  <tr>
   <td>	p-Gleason-Score-4+3
   </td>
   <td>Gleason
   </td>
   <td>
   </td>
   <td>p
   </td>
   <td>4+3
   </td>
   <td>Score
   </td>
  </tr>
</table>



### **Standard Concepts**


    Mostly all of the concepts within the concept class  are standard and valid entities.


### **Domains**

The class-specific entities belong to the Measurement domain as was predefined by Oncology WG perspective. 


## **Concept Relationships**


### **Hierarchy**

Cancer Modifier Staging/Grading Concepts are aligned in hierarchical structure according to step-wise  loss of an attribute and/or within a suffix-prefix level.


<table>
  <tr>
   <td><strong>Hierarchical type</strong>
   </td>
   <td><strong>Concept-Relationship-Concept</strong>
   </td>
   <td><strong>Concept Name </strong>
   </td>
   <td><strong>Attribute1 
(staging system</strong>
   </td>
   <td><strong>Attribute2 (system version)</strong>
   </td>
   <td><strong>Attribute2 (prefix)</strong>
   </td>
   <td><strong>Attribute3 
(aka suffix∓postfix)</strong>
   </td>
   <td><strong>Attribute4 
(staging parameter)</strong>
   </td>
  </tr>
  <tr>
   <td rowspan="3" ><strong>Suffix∓postfix fluctuation</strong>
   </td>
   <td>Concept 1
   </td>
   <td>AJCC/UICC 6th clinical T2a Category
   </td>
   <td>AJCC/UICC
   </td>
   <td>6th 
   </td>
   <td>clinical 
   </td>
   <td>T2a 
   </td>
   <td>Category
   </td>
  </tr>
  <tr>
   <td>Relationship
   </td>
   <td colspan="6" >Is a
   </td>
  </tr>
  <tr>
   <td>Concept 2
   </td>
   <td>	
<p>
AJCC/UICC 6th clinical T2 Category
   </td>
   <td>AJCC/UICC
   </td>
   <td>6th 
   </td>
   <td>clinical 
   </td>
   <td>T2
   </td>
   <td>Category
   </td>
  </tr>
  <tr>
   <td rowspan="3" ><strong>Attribute loss</strong>
   </td>
   <td>Concept 1
   </td>
   <td>AJCC/UICC 6th clinical T2a Category
   </td>
   <td>AJCC/UICC
   </td>
   <td>6th 
   </td>
   <td>clinical 
   </td>
   <td>T2a 
   </td>
   <td>Category
   </td>
  </tr>
  <tr>
   <td>Relationship
   </td>
   <td colspan="6" >Is a
   </td>
  </tr>
  <tr>
   <td>Concept 3
   </td>
   <td>	
<p>
AJCC/UICC clinical T2a Category
   </td>
   <td>AJCC/UICC
   </td>
   <td>
   </td>
   <td>clinical 
   </td>
   <td>T2a 
   </td>
   <td>Category
   </td>
  </tr>
</table>



## **Instructions for ETL**



1. Stages should be used as comprehensive and self-sufficient concept (by default no need to add any type of value)
2. Concepts designed to trigger the Extent Episode and Dynamic Episode 

a) Episodes can not be defined by the Stage only for the entire cancer population. _E.g._ “4a stage in patient with tonsillar HPV-positive cancer is not the same as 4 stage Melanoma (4th stage is not always Metastatic)”

b) More  general rule may be applied only for TNM descriptors and may look like 


   > i) N≥1 ⇒[Invasive Disease](https://athena.ohdsi.org/search-terms/terms/32943)


   > ii) M≥1 ⇒[Metastatic Disease](https://athena.ohdsi.org/search-terms/terms/32944)

c) Upstaging and Downstaging (the increment/reduction  of numeric value of staging parameter)  may be used to define the [Progression Episode](https://athena.ohdsi.org/search-terms/terms/32949) or [Remission episode](https://athena.ohdsi.org/search-terms/terms/32945), respectively. This particular case should be treated with caution with high compliance to study protocol, as definition of specific disease extent episodes may vary from one protocol to other.
