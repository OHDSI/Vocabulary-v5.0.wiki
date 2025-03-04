# **EORTC QLQ**


## **Overview**

The EORTC QLQ represents a series of validated quality of life (QOL) questionnaires, both fully and partially validated, designed to measure various aspects of life quality in cancer patients and survivors. These tools are used in research to understand better the impact of cancer and its treatments on the health-related well-being of patients from diverse cultural backgrounds.

The EORTC QLQ vocabulary was launched with assistance from the EORTC Working Group.


### **Sources**

All EORTC QLQ information is obtained from the [Item Library Website](https://itemlibrary.eortc.org/?returnUrl=%2Fquestionnaires%2F%3Fid%3D23840).

A special function downloads the source files in JSON format.

Each JSON file is a separate questionnaire, which contains questions, question items, etc.

Then a special script imports the data from these JSON files into special database tables:



* eortc_questionnaires
* eortc_questions
* eortc_question_items
* eortc_recommended_wordings
* eortc_languages


## **Transformation**

The procedures for transforming Concepts from the source to the OMOP Standard Vocabularies can be found on the [OHDSI GitHub](https://github.com/OHDSI/Vocabulary-v5.0/tree/master/EORTC).


### Concept names

Concept names are taken directly from the sources, but cleaned of extra spaces, irrelevant symbols, and other unnecessary elements.


### **Concept codes**

The logic for assigning concept codes is custom. To preserve the uniqueness of the concept code, several fields from the sources are used, and these fields vary depending on the type of concept (see Figure 1).



<p>
<img src="images/eortc_schema.png" width="55%" alt="alt_text" title="image_tooltip">
</p>

Figure 1. The methodology for assigning concept codes.


### **Domains**

Three domains are used in the EORTC QLQ vocabulary: Measurement, Observation, and Meas Value. They are assigned according to the [CDM specification](https://ohdsi.github.io/CommonDataModel/cdm54.html#Clinical_Data_Tables).


### **Concept_classes**

Concept classes that are used for the questionnaires: 



* Core

The main questionnaire was developed to assess the quality of life of cancer patients.



* Module

Supplements to the Core questionnaire by disease-, symptom- and population-specific questionnaires called modules.



* CAT

The CAT groups all item banks for the Computer Adapted Testing system.



* Previous

Previous versions are questionnaires that have been updated.



* Standalone

General questionnaires that can be used without the Core questionnaire.

Concept classes that are used for the scales: 



* Symptom Scale
* Time Scale
* Response Scale

Other classes:



* Question
* Issue

Shows the focus of the question.



* Answer
* Direction

Defines a type of situation from the patient's perspective (e.g., feeling pain is in the negative direction).


### **Standard concepts**


<table>
  <tr>
   <td>Concept Class
   </td>
   <td>Standard Concept
   </td>
   <td>Clarification
   </td>
  </tr>
  <tr>
   <td>Time Scale
   </td>
   <td>Non-Standard
   </td>
   <td rowspan="8" >Classification concepts are hierarchical concepts for real concepts within the same class. 
<p>
Despite their existence, classification concepts do not participate in the concept_ancestor.
   </td>
  </tr>
  <tr>
   <td>Time Scale
   </td>
   <td>Classification
   </td>
  </tr>
  <tr>
   <td>Symptom Scale
   </td>
   <td>Non-Standard
   </td>
  </tr>
  <tr>
   <td>Symptom Scale
   </td>
   <td>Classification
   </td>
  </tr>
  <tr>
   <td>Response Scale
   </td>
   <td>Non-Standard
   </td>
  </tr>
  <tr>
   <td>Response Scale
   </td>
   <td>Classification
   </td>
  </tr>
  <tr>
   <td>Question
   </td>
   <td>Non-Standard
   </td>
  </tr>
  <tr>
   <td>Question
   </td>
   <td>Classification
   </td>
  </tr>
  <tr>
   <td>Standalone, Previous, Module, Core, CAT
   </td>
   <td>Non-Standard
   </td>
   <td rowspan="4" >
   </td>
  </tr>
  <tr>
   <td>Issue
   </td>
   <td>Non-Standard
   </td>
  </tr>
  <tr>
   <td>Direction
   </td>
   <td>Non-Standard
   </td>
  </tr>
  <tr>
   <td>Answer
   </td>
   <td>Non-Standard
   </td>
  </tr>
</table>


Table 1. Standardness of the concepts.

Being post-coordinated surveys by nature the content of the vocabulary is treated as non-standard for the majority of data elements ingested. The classificational entries that are added serve as intra-vocabulary classifiers to highlight their intrinsic role/behavior of underlying nonstandard entries.


### Concept Relationships



* There are NO external relationships in the EORTC QLQ vocabulary.
* Internal relationships include (see Table 2 for more details):
    * “Is a/Subsumes” (hierarchical)
    * “Scale of/Has Scale”
    * “Issue of/Has issue”
    * “Direction of/Has Direction”
    * “Answer of/Has Answer”

<table>
  <tr>
   <td>
Concept Class 1
   </td>
   <td>Relationship id
   </td>
   <td>Concept Class 2
   </td>
  </tr>
  <tr>
   <td>Question
   </td>
   <td rowspan="2" >Has Answer
   </td>
   <td rowspan="2" >Answer
   </td>
  </tr>
  <tr>
   <td>Response Scale
   </td>
  </tr>
  <tr>
   <td>Question
   </td>
   <td>Has Direction
   </td>
   <td>Direction
   </td>
  </tr>
  <tr>
   <td>Question
   </td>
   <td>Has Issue
   </td>
   <td>Issue
   </td>
  </tr>
  <tr>
   <td rowspan="2" >[CAT, Core, Module, Previous, Standalone]
   </td>
   <td rowspan="4" >Has Scale
   </td>
   <td>Response Scale
   </td>
  </tr>
  <tr>
   <td>Time Scale
   </td>
  </tr>
  <tr>
   <td rowspan="2" >Question
   </td>
   <td>Response Scale
   </td>
  </tr>
  <tr>
   <td>Time Scale
   </td>
  </tr>
  <tr>
   <td rowspan="3" >Question
   </td>
   <td rowspan="7" >Is a
   </td>
   <td>[CAT, Core, Module, Previous, Standalone]
   </td>
  </tr>
  <tr>
   <td>Question
   </td>
  </tr>
  <tr>
   <td>Symptom Scale
   </td>
  </tr>
  <tr>
   <td>Response Scale
   </td>
   <td>Response Scale
   </td>
  </tr>
  <tr>
   <td rowspan="2" >Symptom Scale
   </td>
   <td>[Core, Module, Previous, Standalone]
   </td>
  </tr>
  <tr>
   <td>Symptom Scale
   </td>
  </tr>
  <tr>
   <td>Time Scale
   </td>
   <td>Time Scale
   </td>
  </tr>
</table>


Table 2. Relationships between concepts based on concept classes.


## **Instructions for ETL**

The vocabulary should be used to populate _*source*_ fields in the Measurement table in your CDM instances. That means that the description associated with source_value should be matched to concept_name or source_value to split concept_code match should be considered as mapping proxies. Custom lookup tables or source_to_concept_map tables can be utilized to make this mapping possible.

<span style="text-decoration:underline;">The Vocabulary is expected to be a semantic backbone in analysis using value_source_concept_id (a pilot study).</span>
