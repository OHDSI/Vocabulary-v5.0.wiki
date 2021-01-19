# CVX
The CDC Vaccine Administered (CVX), developed by the National Center for Immunization and Respiratory Diseases (NCIRD) is a coding system for vaccine preparations. The codes are used for immunization messages and it is a product of the Centers for Disease Control and Prevention (CDC). CVX includes currently more than 200 active and inactive vaccine terms. It also indicates a vaccine’s current availability and the last update time for the vaccine code. Inactive vaccine codes allow users to transmit historical immunization data.

## Sources

All CVX information is obtained from the following sources:

- Centers for Disease Control and Prevention (CDC) [Website](https://www2a.cdc.gov/vaccines/iis/iisstandards/vaccines.asp?rpt=cvx)
- Relationships from CVX Vaccines to CVX [Vaccine Groups](https://www2a.cdc.gov/vaccines/iis/iisstandards/vaccines.asp?rpt=vg)
- The National Library of Medicine (NLM) Website: Relationships from the CVX to the [RxNorm](http://www.nlm.nih.gov/research/umls/rxnorm/docs/rxnormfiles.html) (the RXNCONSO table)


### Transformation
The procedures for transforming Concepts from the source to the OMOP Standard Vocabularies can be found [on the OHDSI GitHub](https://github.com/OHDSI/Vocabulary-v5.0/tree/master/CVX).

### Concept Names
All Concepts are assigned the Full Vaccine Name whereas the Short Description is stored as a Synonym.

### Concept Code
Concept codes are taken from the "CVX Code". 

### Standard Concepts
- If a CVX concept has a standard equivalent in “RxNorm”, it is considered to be Non-standard.
- If a CVX concept does not have a standard equivalent in “RxNorm”, it is considered to be Standard.

### Domains
The majority of CVX concepts are in the “Drug” domain. Only “Tuberculin skin test”-related CVX concepts have the domain of ‘Measurement’ 

### Concept Classes
All CVX concepts have a Concept Class of “CVX”. 

## Concept Relationships


### Hierarchy


## Instructions for ETL

