### Cancer Modifier
### Metastasis 


## Rationale

The Metastasis Concept Class as part of Cancer Modifier Vocabulary is developed to capture facts of distant metastatic spread. 

The Class is designed to be utilized as an obvious trigger of **Metastatic Disease Episode** and in some cases as a trigger of **Progression Episode** from Disease Extent and Disease Dynamic Episode domain classes respectively. 



* The first time a Metastasis occurs the **Metastatic Disease Episode** could be initiated
* Every new distinct concept_id from the class could trigger the **Progression Episode** as the majority of widely used clinical protocols interpret new cancerous lesions as Progression. 

* The concepts are designed as **comprehensive and self-sufficient facts**. However, if **tracking of the Metastasis dynamics** (and episodes) is desired we suggest storing the distinct value_as_concept_id for the same Metastasis concept (measurement_concept_id) to reflect the time course of the metastasis in its origin site. In this respect,for the very first occurrence of each Metastasis you should put the 'Present' as value_as_concept_id, the subsequent occurrences of the metastasis shiold have relevant and logic value.

Values appropriate to explain the dynamics are in the table below:

<table>
  <tr>
   <td>
<strong>value_concept_id</strong>
   </td>
   <td><strong>value_concept_name</strong>
   </td>
   <td><strong>value_concept_class_id</strong>
   </td>
   <td><strong>value_vocabulary_id</strong>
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
   <td colspan="4" ><p style="text-align: right">
… etc</p>

   </td>
  </tr>
</table>




* In case of **several primary malignancies** **link the Metastasis to the Generic Malignancy term** not the certain Primary Cancer Diagnosis.


## Source structure

The Class encompasses about half a thousand concepts primarily designed to capture the fact of distant metastatic spread. The majority of concepts are standard. The concept class was developed de novo as a part of the Oncology OMOP CDM initiative.


<table>
  <tr>
   <td>Concept Standertness 
   </td>
   <td>Number of concepts
   </td>
  </tr>
  <tr>
   <td>Standard
   </td>
   <td>529
   </td>
  </tr>
  <tr>
   <td>Non-Standard*
   </td>
   <td>50
   </td>
  </tr>
</table>


*The existence of Non-Standard concepts is attributed to nature of development process of ontology


## Relationships


# Hierarchy

The concepts in the Class are structurized in internal hierarchical relationships to ease the phenotyping and querying.

_See the example of a branch_

_Metastasis to ethmoid bone  **Is a ->**	Metastasis to bone of skull  **Is a ->**	Metastasis to bone  **Is a ->**    Metastasis_

_This is inherited in CONCEPT_ANCESTOR_


# Finding site signature

The concepts are also linked to special anatomical sites according to the metastasis location. These links are built to be used for easy querying depending on special research scenarios as they provide access to the major Standard OMOP terminology - SNOMED. 