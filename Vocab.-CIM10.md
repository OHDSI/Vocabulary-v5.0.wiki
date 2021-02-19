# CIM10

CIM10 is the [French version of the ICD10 classification](https://www.atih.sante.fr/nomenclatures-de-recueil-de-linformation/cim). 
The initial release has been initially created from the 2020 version. This version would therefore lack some historic, now deprecated, entries.

Existing matching codes in ICD10 (WHO) have been used for

* applying English translation and
* mapping to standard concepts

Codes that were only present in CIM10 but not the International version have been auto-translated and the translation curated for manual mapping.

For general information about the International Classification of Diseases, tenth revision, please review the [ICD10](https://github.com/OHDSI/Vocabulary-v5.0/wiki/Vocab.-ICD10) page. 

## Sources
The source data is provided by [atih](https://www.atih.sante.fr/nomenclatures-de-recueil-de-linformation/cim) (Agence technique de l'information sur l'hospitalisation) in [ClaML format](https://www.atih.sante.fr/cim-10-fr-usage-pmsi-au-format-claml).


The vocabulary is retrieved from the Health Insurance download page and converted to OMOP vocabulary format, respecting the hierarchy represented in it and keeping diagnosis groups associated with each code.
## Domains
* Condition
* Measurement
* Observation
* Procedure

## Сoncept Classes
* ICD10 Hierarchy
* ICD10 Code

If there is community demand, historic versions going back a couple of years could be added.
