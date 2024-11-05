# **CMS Place of Service**


## **Overview**

The CMS Place of Service Vocabulary is used to specify the type of location where healthcare services are provided. 


### **Sources**

The CMS Place of Service vocabulary originates from [CMS (Centers for Medicare and Medicaid Services)](https://www.cms.gov/medicare/coding-billing/place-of-service-codes/code-sets), which defines locations where healthcare services may be delivered. It is commonly used in claims data to indicate the physical location where services were provided.


### **Concept Names**

Place of Service concepts have one distinct name per concept.


### **Concept Code**

Place of Service Codes are two-digit numeric codes that represent specific service locations. 


### **Domains**

The Place of Service concepts are in the ‘Visit’ domain. 


### **Concept Classes**

Concept Classes for Place of Service fall under 'Visit'.


## **Concept Relationships**


### **Hierarchy**

‘Place of Service’ Concepts are non-Standard Concepts and therefore do not participate in the hierarchy of the CONCEPT_ANCESTOR table.


## **Instructions for ETL**

‘Place of Service’ concepts are non-Standard. That means they have to be mapped to the corresponding Standard Concepts using the CONCEPT_RELATIONSHIP table ("Maps to" records).  They are mapped to single Visit Concepts, generating one-to-one records in the Visit table.
