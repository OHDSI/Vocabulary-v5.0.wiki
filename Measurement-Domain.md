## **Measurement Domain**

The Measurement Domain contains records of Measurements that are represented by structured values (numerical or categorical) obtained through the standardized testing or examination of a Person or Person's sample. In OMOP CDM, Measurements include the following:



* Laboratory tests (= laboratory procedures)
* Vital signs (= vitals)
* Pathology reports with quantitative findings
* Assessment instruments as staging, scales, and scores (not all of them)
* Observable entities with the information about a quality/property to be observed (not all of them)
* Some Clinical Findings with qualitative results of testing

The difference between a Measurement and Procedure is that a Measurement is about quantity, size, weight, distance, or capacity of a substance compared to a designated standard while a Procedure is a particular activity or process ordered by, or carried out by, a healthcare provider on the patient for a diagnostic or therapeutic purpose.


### **Overall Structure**

Standard Concepts are taken from the following vocabularies:


<table>
  <tr>
   <td><strong>vocabulary_id</strong>
   </td>
   <td><strong>number of concepts</strong>
   </td>
  </tr>
  <tr>
   <td>LOINC
   </td>
   <td>70104
   </td>
  </tr>
  <tr>
   <td>SNOMED
   </td>
   <td>13758
   </td>
  </tr>
  <tr>
   <td>CPT4
   </td>
   <td>1436
   </td>
  </tr>
  <tr>
   <td>NAACCR
   </td>
   <td>1414
   </td>
  </tr>
  <tr>
   <td>HCPCS
   </td>
   <td>105
   </td>
  </tr>
  <tr>
   <td>Nebraska Lexicon
   </td>
   <td>19
   </td>
  </tr>
  <tr>
   <td>OMOP Extension
   </td>
   <td>18
   </td>
  </tr>
  <tr>
   <td>PPI
   </td>
   <td>8
   </td>
  </tr>
  <tr>
   <td>SNOMED Veterinary
   </td>
   <td>2
   </td>
  </tr>
  <tr>
   <td>OPCS4
   </td>
   <td>1
   </td>
  </tr>
</table>


All Standard Concepts of the Measurement Domain are intended to populate the “measurement_concept_id” field in [the MEASUREMENT Standardized Clinical Data Table](https://github.com/OHDSI/CommonDataModel/wiki/MEASUREMENT/).


### **Relationships**

All Source Vocabularies containing Measurements are mapped to Standard Concepts through the “Maps to” relationships (with the reverse of “Mapped from”). The mapping is either provided by the source or developed by the Vocabulary Team.


### **Hierarchical crosswalks for Measurements**

In OMOP CDM, a holistic hierarchy for Measurements is not available yet. However, there is a list of hierarchical crosswalks serving to simplify the process of concept set creation with the use of ancestry:


<table>
  <tr>
   <td><strong>parental vocabulary_id</strong>
   </td>
   <td><strong>child vocabulary_id</strong>
   </td>
   <td><strong>number of hierarchical crosswalks</strong>
   </td>
  </tr>
  <tr>
   <td>SNOMED
   </td>
   <td>LOINC
   </td>
   <td>17654
   </td>
  </tr>
  <tr>
   <td>SNOMED
   </td>
   <td>CPT4
   </td>
   <td>1995
   </td>
  </tr>
  <tr>
   <td>SNOMED
   </td>
   <td>HCPCS
   </td>
   <td>42
   </td>
  </tr>
  <tr>
   <td>SNOMED
   </td>
   <td>OMOP Extension
   </td>
   <td>20
   </td>
  </tr>
  <tr>
   <td>SNOMED
   </td>
   <td>OPCS4
   </td>
   <td>7
   </td>
  </tr>
  <tr>
   <td>SNOMED
   </td>
   <td>SNOMED Veterinary
   </td>
   <td>4
   </td>
  </tr>
  <tr>
   <td>SNOMED
   </td>
   <td>Nebraska Lexicon
   </td>
   <td>2
   </td>
  </tr>
</table>

