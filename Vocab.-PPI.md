# PPI (Participant Provided Information)

PPI is a coding system for questionnaires and self-completed surveys, that is provided by the All of Us Research Program. 

## Sources
All PPI concepts and hierarchical relationships are obtained from the All of Us PPI Codebook and its electronic successors. There are two versions of representation in the OMOP vocabulary where in the older version previously created surveys have precoordinated question-answer pairs and in the newer version, questions and answer were represented separately and answers can be reused within one survey (as in there is only one "yes" answer per survey). 

### Source structure
PPI Questionnaires structure consists of Modules, Topics, Questions and Answers. 

| PPI source type value | Description | 
| ---- | ---- | 
| Module | A superior PPI entity representing a thematic set of topics, questions, and answers.<br>Currently, the following Modules are available:<br>1) Consent PII<br>2) Refresher Consent<br>3) EHR Consent PII<br>4) Family History<br>5) Personal Medical History<br>6) Healthcare Access & Utilization<br>7) Lifestyle<br>8) Overall Health<br>9) The Basics<br>10) PMI<br>11) GROR Survey<br>12) Primary Consent Update<br>13) Sharing Your Electronic Health Records<br>14)COVID-19 Participant Experience (COPE) **> from here on new model**<br>15) Mental Health and Well-Being Module<br>16) Summer 2021 Minute Survey on COVID-19 Vaccines<br>17) Fall 2021 Minute Survey on COVID-19 Vaccines<br>18) Behavioral Health and Personality<br>19) Emotional Health History and Well-Being| 
| Topic | A semantic module section containing a thematic set of questions or answers | 
| Question | A multiple-choice or open-ended question requesting information | 
| Answer | An answer representing a defined statement or free text | 

## Concept Names

PPI source names are represented in a “display” field. However, to avoid concept name duplicates, modified PPI names have been made through the parsing of their source codes (values of a “pmi_code” field). Original “display” values were put into the CONCEPT_SYNONYM table.

## Standard concept

If a PPI concept has a standard LOINC or SNOMED equivalent, it is considered to be Non-standard. If a PPI concept does not have a standard LOINC or SNOMED equivalent, it is considered to be Standard. However, these concepts are meant to be used in the All of Us context and standard concepts in PPI should normally **not be used as target concepts** in ETL steps for other OMOP CDM implementations.

## **Domains and Concept Classes**


<table>
  <tr>
   <td><strong>PPI source type value</strong>
   </td>
   <td><strong>Concept Class</strong>
   </td>
   <td><strong>Domain</strong>
   </td>
  </tr>
  <tr>
   <td>Module
   </td>
   <td>Module
   </td>
   <td>Observation
   </td>
  </tr>
  <tr>
   <td>Topic
   </td>
   <td>Topic
   </td>
   <td>Observation
   </td>
  </tr>
  <tr>
   <td>Question
   </td>
   <td>Question
   </td>
   <td>Observation
   </td>
  </tr>
  <tr>
   <td>Answer
   </td>
   <td>Answer
   </td>
   <td>Observation
   </td>
  </tr>
  <tr>
   <td>Protocol modification
   </td>
   <td>PPI Modifier
   </td>
   <td>Observation
   </td>
  </tr>
  <tr>
   <td>Physical measurement
   </td>
   <td>Clinical Observation
   </td>
   <td>Measurement
   </td>
  </tr>
</table>



## **Concept Relationships**


### **Internal PPI relationships**


<table>
  <tr>
   <td><strong>Relationship</strong>
   </td>
   <td><strong>From</strong>
   </td>
   <td><strong>To</strong>
   </td>
   <td><strong>Reverse Relationship</strong>
   </td>
  </tr>
  <tr>
   <td rowspan="4" >PPI parent code of
   </td>
   <td>PPI Module
   </td>
   <td>- Respective PPI Topic
<p>
- Respective PPI Question
<p>
- Respective PPI Answer
   </td>
   <td rowspan="4" >Has PPI parent code
   </td>
  </tr>
  <tr>
   <td>PPI Topic
   </td>
   <td>- Respective PPI Topic
<p>
- Respective PPI Question
<p>
- Respective PPI Answer
   </td>
  </tr>
  <tr>
   <td>PPI Question
   </td>
   <td>- Respective PPI Topic
<p>
- Respective PPI Question
<p>
- Respective PPI Answer
   </td>
  </tr>
  <tr>
   <td>PPI Answer
   </td>
   <td>- Respective PPI Question OR Topic
   </td>
  </tr>
  <tr>
   <td>Answer of (PPI)
   </td>
   <td>PPI Answer
   </td>
   <td>- Respective Standard PPI Question
   </td>
   <td>Has answer (PPI)
   </td>
  </tr>
  <tr>
   <td rowspan="5" >Maps to
   </td>
   <td>PPI Module
   </td>
   <td>The same PPI Module as a Standard concept
   </td>
   <td rowspan="5" >Mapped from
   </td>
  </tr>
  <tr>
   <td>PPI Topic
   </td>
   <td>The same PPI Topic as a Standard concept
   </td>
  </tr>
  <tr>
   <td>PPI Question
   </td>
   <td>The same PPI Question as a Standard concept
   </td>
  </tr>
  <tr>
   <td>PPI Modifier
   </td>
   <td>The same PPI Modifier as a Standard concept
   </td>
  </tr>
  <tr>
   <td>PPI Clinical Observation
   </td>
   <td>The same PPI Clinical Observation as a
<p>
Standard concept
   </td>
  </tr>
  <tr>
   <td>Maps to (obligatory with “Maps to value”)
   </td>
   <td>PPI Answer
   </td>
   <td>Standard PPI Question or Topic
   </td>
   <td>Mapped from
   </td>
  </tr>
  <tr>
   <td rowspan="2" >Is a
   </td>
   <td>PPI Topic
   </td>
   <td>- Parental Standard PPI Module
<p>
- Parental Standard PPI Topic
<p>
- Parental Standard PPI Question
   </td>
   <td rowspan="2" >Subsumes
   </td>
  </tr>
  <tr>
   <td>PPI Question
   </td>
   <td>- Parental Standard PPI Module
<p>
- Parental Standard PPI Topic
<p>
- Parental Standard PPI Question
   </td>
  </tr>
</table>



### **External PPI relationships**

A purpose of External PPI relationships is the following:



* to build PPI-LOINC-SNOMED hierarchical crosswalks based on the Internal PPI Hierarchy.
* to simplify s cross-analysis of patient-related information with a context of combined use of the PPI and other coding systems.

<table>
  <tr>
   <td>
<strong>Relationship</strong>
   </td>
   <td><strong>From</strong>
   </td>
   <td><strong>To</strong>
   </td>
   <td><strong>Reverse Relationship</strong>
   </td>
  </tr>
  <tr>
   <td>Answer of (PPI)
   </td>
   <td>PPI Answer
   </td>
   <td>Standard LOINC/SNOMED equivalent of a parental Non-standard PPI Question
   </td>
   <td>Has answer (PPI)
   </td>
  </tr>
  <tr>
   <td rowspan="2" >Maps to
   </td>
   <td>PPI Question
   </td>
   <td>Standard LOINC/SNOMED equivalent
   </td>
   <td rowspan="2" >Mapped from
   </td>
  </tr>
  <tr>
   <td>PPI Clinical Observation
   </td>
   <td>Standard LOINC/SNOMED equivalent
   </td>
  </tr>
  <tr>
   <td>Maps to (obligatory with “Maps to value”)
   </td>
   <td>PPI Answer
   </td>
   <td>Standard LOINC/SNOMED equivalent of a parental Non-standard PPI Question or Topic
   </td>
   <td>Mapped from
   </td>
  </tr>
  <tr>
   <td>Maps to value (obligatory with “Maps to”)
   </td>
   <td>PPI Answer
   </td>
   <td>Standard LOINC/SNOMED equivalent of an Answer value
   </td>
   <td>Value mapped from
   </td>
  </tr>
  <tr>
   <td rowspan="2" >Is a
   </td>
   <td>PPI Question
   </td>
   <td>Standard LOINC/SNOMED equivalent of a parental PPI concept
   </td>
   <td rowspan="2" >Subsumes
   </td>
  </tr>
  <tr>
   <td>PPI Topic
   </td>
   <td>Standard LOINC/SNOMED equivalent of a parental PPI concept
   </td>
  </tr>
</table>



### **Hierarchical crosswalks**

The PPI Hierarchical crosswalks include only standard concepts. A PPI standard concept value depends on the existence of an equivalent mapping either to the SNOMED or LOINC. A standard SNOMED/LOINC equivalent, if present, takes the place of a non-standard PPI concept in the Internal PPI Hierarchy and adopts all its ancestors and descendants.


### **Mapping logic**

**1) Mapping of PPI Questions**
Note, that for the answers-containing Topics the same logic was used.
![Mapping of PPI Questions](https://github.com/user-attachments/assets/bf8ff9bc-a2cd-454b-b5d0-39c78fa83572)
      
**2) Mapping of Answers**

![Mapping of PPI Answers](https://github.com/user-attachments/assets/77d332fb-526e-44ce-be57-57d9a8122b45)



**3) Mapping of Measurements**

![Mapping of PPI Measurements](https://github.com/user-attachments/assets/18a312d0-9f9a-4bd8-9cfb-2b1110e1978a)

