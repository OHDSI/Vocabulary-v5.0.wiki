This document is intended to be used for adding new complex vocabularies to the OHDSI Standardized Vocabularies or refreshing existing ones.

_Authors: Oleg Zhuk, Anna Ostropolets._

_Version: 0.1_

_Date of last modification: 01/07/2023_

## Adding a vocabulary

Community contribution part II is currently work in progress. If you would like to add a new complex vocabulary or refresh an existing one, please contact the Vocabulary Team or come to the [Vocabulary WG meeting](https://www.ohdsi.org/upcoming-working-group-calls/).

## Refreshing a vocabulary

If you would like to refresh an existing vocabulary in the OHDSI Standardized Vocabularies (one that is not on the [roadmap](https://github.com/OHDSI/Vocabulary-v5.0/wiki/Release-planning)), you should first familiarize yourself with existing code in a corresponding folder on [GitHub](https://github.com/OHDSI/Vocabulary-v5.0). You will be required to run the load stage on the new version of the vocabulary locally and perform QA/QC prior to forwarding it to the Vocabulary Team and initiating the official refresh.

### Step 0: prerequisites

You will need a PostgreSQL database populated with up-to-date snapshot of the vocabularies dowloaded from Athena (vocabulary bundle depends on the vocabulary you want to refresh and generally includes the vocabulary itself plus all dependencies such as the vocabularies your vocabulary has relationships to).

### Step 1: load_stage

Execute load_stage from the corresponding GitHub folder incorporating all new content and possible changes, including manual work.

### Step 2: QA/QC p.I

As the result of the previous step, you will populate so-called stage tables (concept_relationship_stage, concept_stage, etc.) that mimic basic tables (concept_relationship, concept, etc.). Once you run the load_stage from the corresponding folder, you will need to perform [QA/QC procedures](https://github.com/OHDSI/Vocabulary-v5.0/blob/master/working/packages/QA_TESTS/create_qa_tests.sql).

### Step 3: generic update
[GenericUpdate](https://github.com/OHDSI/Vocabulary-v5.0/blob/master/working/generic_update.sql) function integrates the content of the _stage tables into basic tables and assigns concept_ids. Running it enables examination of the content in the format you are familiar with (closer to what gets distributed to the users with Athena).

### Step 4: QA/QC p.II

This part of QA is done semi-automatically:
- execute [get_checks](https://github.com/OHDSI/Vocabulary-v5.0/blob/master/working/packages/QA_TESTS/create_qa_tests.sql) function to automatically check the compliance of the resulting basic tables to the OMOP rules. The execution time may vary, it is a heavy query
- check high-level statistics (other functions from [this folder](https://github.com/OHDSI/Vocabulary-v5.0/tree/master/working/packages/QA_TESTS))
- run [manual_checks_after_generic](https://github.com/OHDSI/Vocabulary-v5.0/blob/master/working/manual_checks_after_generic_update.sql) to review everything manually. 
