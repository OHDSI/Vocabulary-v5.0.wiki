# **Cancer Modifier Metastasis vocabulary**


## **Overview**

Being a part of the Cancer Modifier Vocabulary, the Metastasis Concept Class is developed to capture facts of **distant$ **metastatic spread.


## **Concept Relationships**


### **Hierarchy**

The concepts in the Class are organized in internal hierarchical relationships to ease phenotyping and querying.


<table>
  <tr>
   <td>Root Concept
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/36769180">Metastasis </a>
   </td>
  </tr>
  <tr>
   <td colspan="2" >↓Subsumes
   </td>
  </tr>
  <tr>
   <td>Concept-1
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/36769301">Metastasis to bone</a>
   </td>
  </tr>
  <tr>
   <td colspan="2" >↓Subsumes
   </td>
  </tr>
  <tr>
   <td>Concept-2
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/35226077">Metastasis to bone of skull</a>
   </td>
  </tr>
  <tr>
   <td colspan="2" >↓Subsumes
   </td>
  </tr>
  <tr>
   <td>Concept-3
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/35226137">Metastasis to ethmoid bone</a>
   </td>
  </tr>
</table>



### **Finding site signature**

The concepts are also linked to special anatomical sites according to the metastasis location. These links are built to be used to provide access to the major Standard OMOP terminology - SNOMED.


## **Instructions for ETL**

The concept class is designed to be used as a trigger for [Metastatic Disease](https://athena.ohdsi.org/search-terms/terms/32944) Episode and in some cases as a trigger of [Progression Episode](https://athena.ohdsi.org/search-terms/terms/32949) from Disease Extent and Disease Dynamic [Episode ](https://github.com/OHDSI/OncologyWG/wiki/EPISODE)classes respectively.



* The first time a Metastasis occurs -  the Metastatic Disease Episode has to be initiated. Once metastatic - always metastatic.
* Every new distinct concept_id from the class could trigger the Progression Episode as the majority of widely used clinical protocols interpret new cancerous lesions as Progression.
* The concepts are designed as comprehensive and self-sufficient facts, thus there is NO need to use value_as_concept_id.
    * If tracking of Metastatic disease dynamics is desired, then the facts may be stored as postcoordinated pairs (event and value). In this case, we suggest storing the distinct value_as_concept_id for the same Metastasis concept (measurement_concept_id) to reflect the time course of the metastasis development. For value examples see the table below.

<table>
  <tr>
   <td>
value_concept_id
   </td>
   <td>value_concept_name
   </td>
   <td>value_concept_class_id
   </td>
   <td>value_vocabulary_id
   </td>
  </tr>
  <tr>
   <td>4181412
   </td>
   <td>Present
   </td>
   <td>Meas Value
   </td>
   <td>SNOMED
   </td>
  </tr>
  <tr>
   <td>4132135
   </td>
   <td>Absent
   </td>
   <td>Meas Value
   </td>
   <td>SNOMED
   </td>
  </tr>
  <tr>
   <td>4128639
   </td>
   <td>Decrease
   </td>
   <td>Meas Value
   </td>
   <td>SNOMED
   </td>
  </tr>
  <tr>
   <td>4123515
   </td>
   <td>Increase
   </td>
   <td>Meas Value
   </td>
   <td>SNOMED
   </td>
  </tr>
  <tr>
   <td colspan="4" >… etc
   </td>
  </tr>
</table>




* $To denote the Lymph Node involvement, please use the Nodes concept class concept irrespective of pattern of lymphonodular spread(regional=local and metastatic=distant). The potential target for (distant) ‘Metastasis to lymph nodes’ is[ Distant Lymph Nodes](https://athena.ohdsi.org/search-terms/terms/36769243) concept. Potential structure of Nodes concept class and it’s interaction with Metastasis class is discussed in [Issue](https://github.com/OHDSI/Vocabulary-v5.0/issues/645). 