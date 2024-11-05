# Specialty 


## **Overview**

The Specialty Vocabulary categorizes medical specialties, allowing for standardized communication, documentation, and billing. It helps in defining roles, training requirements, and referral processes within the healthcare system.


### **Sources**

**[American Medical Association](https://www.ama-assn.org/) (AMA)**: Provides standards for medical specialties and subspecialties.

**[American Board of Medical Specialties](https://www.abms.org/member-boards/specialty-subspecialty-certificates/) (ABMS)**: Offers a comprehensive list of recognized specialties and their corresponding certification requirements.

**[National Provider Identifier](https://npiregistry.cms.hhs.gov/search) (NPI)**: Contains information about healthcare providers, including their specialties.


### **Concept Names**

All Concepts are assigned the Full Source Name whereas the Short Description is stored as a Synonym.


### **Concept Code**

Concept codes are taken from the ‘Specialty Code’.


### **Domains**

The Specialty Vocabulary concepts are in the ‘Provider’ domain. 

**Concept Classes**

The Specialty Vocabulary concepts are composed from the following Concept Classes.


<table>
  <tr>
   <td><strong>Class</strong>
   </td>
   <td><strong>Notes</strong>
   </td>
  </tr>
  <tr>
   <td>Provider
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Physician Specialty
   </td>
   <td>
   </td>
  </tr>
</table>



## **Concept Relationships**


### **Hierarchy**

Specialty Vocabulary concepts are non-Standard Concepts and therefore do not participate in the hierarchy of the CONCEPT_ANCESTOR table.


## **Instructions for ETL**

Specialty Vocabulary concepts are non-Standard. That means they have to be mapped to the corresponding Standard Concepts using the CONCEPT_RELATIONSHIP table ("Maps to" records). They are mapped to single Provider Concepts, generating one-to-one records in the Provider table.
