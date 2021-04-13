# DRG
Diagnosis-related group (DRG) is a patient classification system that standardizes prospective payment to hospitals and encourages cost containment initiatives. In general, a DRG payment covers all charges associated with an inpatient stay from the time of admission to discharge. 

## MS-DRG
A Medicare Severity-Diagnosis Related Group is a classification system (referred to as DRG) for inpatient discharges, which adjusts payments under the Inpatient Prospective Payment System (IPPS) based on appropriate weighting factors assigned to each DRG. In OMOP CDM, MS-DRG is represented as a separate concept class from DRG.

## Sources
The vocabulary is retrieved from the [Centers for Medicare and Medicaid Services (CMS) Website](https://www.cms.gov/Medicare/Medicare-Fee-for-Service-Payment/AcuteInpatientPPS/Acute-Inpatient-Files-for-Download).

### Transformation
The procedures for transforming Concepts from the source to the OMOP Standard Vocabularies can be found [on the OHDSI GitHub](https://github.com/OHDSI/Vocabulary-v5.0/tree/master/DRG).

### Concept Names
All Concepts are assigned the longest of all available names.

### Concept Code
Concept Codes are 3-digit DRG codes. 

### Standard Concepts
MS-DRG codes are mostly standard. 

## Domains
All DRG concepts are of the Observation domain.
| Domain | Notes | 
| ----- | ----- |  
| Observation | |

## Concept Classes
| Class | Notes | 
| ----- | ----- |  
| DRG | |
| MS-DRG | |