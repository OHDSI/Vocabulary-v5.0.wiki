# **Cancer Modifier: Staging/Grading Concept Class**


## **Overview**

The Staging/Grading Concept Class was designed as part of the Cancer Modifier Vocabulary and was primarily developed to represent facts of staging related parameters and grading attributes of each cancer.

Not only pure staging and grading parameters were added but also additional parameters that complement outcomes and responses to therapy such as “partial response” over “complete response” and additional descriptions that go beyond the normal numeric stage definition such as “extensive disease”.

**Concept Names**

Concept names are constructed as combinations of several data attributes retrieved by source name parsing with deduplication and alignment through look-up tables.

The examples are listed below


<table>
  <tr>
   <td><strong>Concept Name </strong>
   </td>
   <td><strong>Attribute1 \
(staging system</strong>
   </td>
   <td><strong>Attribute2 (system version)</strong>
   </td>
   <td><strong>Attribute3 (prefix)</strong>
   </td>
   <td><strong>Attribute4 \
(suffix∓postfix)</strong>
   </td>
   <td><strong>Attribute5 \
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

Staging/Grading concept codes are built in the same fashion as their names.

In general, the atomic attributes of conсept codes are concatenated by ‘-’. The ‘_’ symbol is used to separate the version of the staging system.


<table>
  <tr>
   <td><strong>Concept Code</strong>
   </td>
   <td><strong>Attribute1 \
(staging system</strong>
   </td>
   <td><strong>Attribute2 (system version)</strong>
   </td>
   <td><strong>Attribute2 (prefix)</strong>
   </td>
   <td><strong>Attribute3 \
(aka suffix∓postfix)</strong>
   </td>
   <td><strong>Attribute4 \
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
   <td><strong>Attribute1 \
(staging system</strong>
   </td>
   <td><strong>Attribute2 (system version)</strong>
   </td>
   <td><strong>Attribute2 (prefix)</strong>
   </td>
   <td><strong>Attribute3 \
( suffix)</strong>
   </td>
   <td><strong>Attribute4 \
(staging parameter)</strong>
   </td>
  </tr>
  <tr>
   <td rowspan="3" ><strong>Suffix  Hierarchy</strong>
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
   <td><strong>T2a </strong>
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
   <td><strong>T2</strong>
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
   <td><strong>6th </strong>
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
2. Concepts designed to trigger the [Extent Episode and Dynamic Episode ](https://github.com/OHDSI/OncologyWG/wiki/EPISODE)

a) Episodes **can not** be defined by a Stage for different cancer types. _E.g._ A 4a stage for a patient with tonsillar HPV-positive cancer is not the same as a 4 stage Melanoma (_“4th stage is not always Metastatic”_).

b) A more general rule may be applied only for TNM descriptors and should look like 


    i) N≥1 ⇒ [Invasive Disease](https://athena.ohdsi.org/search-terms/terms/32943)


    ii) M≥1 ⇒ [Metastatic Disease](https://athena.ohdsi.org/search-terms/terms/32944)

c) Upstaging and Downstaging (the increase/reduction of the numeric value of a staging parameter)  may be used to define the [Progression Episode](https://athena.ohdsi.org/search-terms/terms/32949) or [Remission episode](https://athena.ohdsi.org/search-terms/terms/32945), respectively. This particular case should be treated with caution with high compliance to study protocol, as definition of specific disease extent episodes may vary from one protocol to other.