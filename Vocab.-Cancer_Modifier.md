### [Cancer Modifier. Metastasis fact coverage](https://github.com/OHDSI/Vocabulary-v5.0/wiki/Cancer_Modifier.-Metastasis)
### [Cancer Modifier. Staging and Grading fact coverage](https://github.com/OHDSI/Vocabulary-v5.0/wiki/Cancer-Modifier.-Staging-and-Grading)

# **Cancer Modifier vocabulary**

## **Overview**

The vocabulary is designed to represent major cancer related attributes such as staging and grading parameters, spread of disease characteristics (lymph nodes and metastasis), additional histological and molecular characteristics of the tumor.

The attributes were derived from variety of cancer specific ontologies (NAACCR, NCIt etc).


### **Sources**

The source data is provided by



1. [NAACCR](https://www.naaccr.org/data-standards-data-dictionary) in XML format.
2. [NCIt](http://evs.nci.nih.gov/ftp1/NCI_Thesaurus) in FLAT format.


### **Transformation**

The procedures for transforming Concepts from the source to the OMOP Standard Vocabularies can be found[ on the OHDSI GitHub](https://github.com/OHDSI/Vocabulary-v5.0/tree/master/Cancer%20Modifier). 

**Concept Names**

The majority of concept names inherits the name of the exact attribute from concept class combined with deduplicated, explicit atomic semantic units (coming from parsing of source concept names using different delimiters).


<table>
  <tr>
   <td><strong>Concept Name </strong>
   </td>
   <td><strong>Attribute1</strong>
   </td>
   <td><strong>Attribute2</strong>
   </td>
   <td><strong>Attribute3</strong>
   </td>
   <td><strong>Attribute4</strong>
   </td>
   <td><strong>Attribute5</strong>
   </td>
  </tr>
  <tr>
   <td>	AJCC/UICC 6th clinical T2a Category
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
   <td>Metastasis to acromion
   </td>
   <td>Metastasis to 
   </td>
   <td>acromion
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
</table>


**Concept Code**

Being an de novo created OMOP Vocabulary the bigger part  of concepts has OMOP-generated codes, while staging/grading concept codes are built in the same fashion as names.


<table>
  <tr>
   <td><strong>Concept Code</strong>
   </td>
   <td><strong>Attribute1</strong>
   </td>
   <td><strong>Attribute2</strong>
   </td>
   <td><strong>Attribute3</strong>
   </td>
   <td><strong>Attribute4</strong>
   </td>
   <td><strong>Attribute5</strong>
   </td>
  </tr>
  <tr>
   <td>	c-6th_AJCC/UICC-T2a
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
</table>



### **Distribution of valid Standard/Non-standard Concepts**

Mostly all of the concepts within the Cancer Modifier vocabulary are standard and valid entities.


<table>
  <tr>
   <td><strong>concept_class_id</strong>
   </td>
   <td><strong>standard_concept</strong>
   </td>
   <td><strong>count</strong>
   </td>
  </tr>
  <tr>
   <td>Dimension
   </td>
   <td>S
   </td>
   <td>18
   </td>
  </tr>
  <tr>
   <td>Extension/Invasion
   </td>
   <td>S
   </td>
   <td>544
   </td>
  </tr>
  <tr>
   <td>Histopattern
   </td>
   <td>S
   </td>
   <td>444
   </td>
  </tr>
  <tr>
   <td>Margin
   </td>
   <td>S
   </td>
   <td>433
   </td>
  </tr>
  <tr>
   <td>Metastasis
   </td>
   <td>S
   </td>
   <td>529
   </td>
  </tr>
  <tr>
   <td>Morph Abnormality
   </td>
   <td> 
   </td>
   <td>15
   </td>
  </tr>
  <tr>
   <td>Nodes
   </td>
   <td>S
   </td>
   <td>192
   </td>
  </tr>
  <tr>
   <td>Qualifier Value
   </td>
   <td> 
   </td>
   <td>7
   </td>
  </tr>
  <tr>
   <td>Staging/Grading
   </td>
   <td>S
   </td>
   <td>2629
   </td>
  </tr>
  <tr>
   <td>Topography
   </td>
   <td>S
   </td>
   <td>518
   </td>
  </tr>
</table>



### 


### **Domains**

The majority of Cancer Modifier concepts are in the “Measurement” domain. 


### **Concept Classes**


<table>
  <tr>
   <td rowspan="2" >Status
   </td>
   <td rowspan="2" >Concept Class
   </td>
   <td colspan="3" >Modeling parameters
   </td>
   <td colspan="3" >Concept niche
   </td>
  </tr>
  <tr>
   <td>Hierarchical
   </td>
   <td>Atrributive
   </td>
   <td>Precoordianted (self sufficient by default)
   </td>
   <td>Episode triggering
   </td>
   <td>Phemotyping of complex biological structures
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td rowspan="3" >proceeded
   </td>
   <td>Dimension
   </td>
   <td>✓
   </td>
   <td>✓
   </td>
   <td>X
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Metastasis
   </td>
   <td>✓
   </td>
   <td>
   </td>
   <td>✓
   </td>
   <td>✓
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Staging/Grading 
   </td>
   <td>✓
   </td>
   <td>
   </td>
   <td>✓
   </td>
   <td>✓
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td rowspan="5" >Non-proceeded (sorted by priority decline)
   </td>
   <td>Nodes
   </td>
   <td>✓
   </td>
   <td>
   </td>
   <td>✓
   </td>
   <td>✓
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Histopattern
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>✓
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Margin
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Extension/Invasion  
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Topography
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
</table>


## **Concept Relationships**


### **Hierarchy**

Cancer Modifier Concepts are Standard Concepts but do not participate in the hierarchy of the CONCEPT_ANCESTOR table because there are no links between them and other standard concepts.

Some concept classes have internal hierarchy to represent relationships between concepts, such as sites of metastatic spread, staging/grading parameters with different level of granularity .


## **Instructions for ETL**

The Cancer Modifier are meant to be target concepts during most cancer-specific ETL conversions.