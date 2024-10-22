
This document summarizes the current quality assurance and control process for vocabulary. 

_Authors_: Christian Reich, Anna Ostropolets, Alexander Davydov

_Version_: 1.2

_Date last updated_: 10/22/24


## Overview

Vocabularies enter the overall Standardized Vocabulary system through a process called "refresh". Even the initial introduction of a vocabulary is treated as a Refresh, except against an empty prior version. The refresh introduces new or modifies existing records in the CONCEPT, CONCEPT\_SYNONYM and CONCEPT\_RELATIONSHIP tables. Other vocabulary tables such as VOCABULARY, RELATIONSHIP, CONCEPT\_CLASS etc. are not handled through this process, they are maintained manually.

Refreshing the Vocabularies and producing a new version consists of three steps: staging, integration and release (more details can be found [here](https://github.com/OHDSI/Vocabulary-v5.0/wiki/Vocabulary-development-process)). QC is performed throughout this process.

Currently, quality is managed through four distinct mechanisms:

- **Quality issue tracking and resolution.** If users in the OHDSI community find an issue with the vocabularies or have a question they post these either in the [Vocabulary category](https://forums.ohdsi.org/c/vocabulary-users/14) of the OHDSI Forum or in the [GitHub Issue](https://github.com/OHDSI/Vocabulary-v5.0/issues) section of the Vocabulary repository. Both methods are equally welcome, the Forum has greater visibility, but GitHub is used as a mechanism for discussing and closing issues. Both resources are monitored and responded to the users for feedback and clarification. Team members take turns in having monitor duty.
- **Quality control scripts.** These scripts contain tests to detect deviations from the rules of how the content of the vocabulary tables is expected to behave. Currently, these are part of the intermediate check (check\_stage\_table) and final check (get\_checks) scripts (see below). Intermediate checks are mostly conformance checks. Some of drug input table checks are also logic (integrity) checks. Final checks are logic checks.
- **Quality enforcing scripts.** These scripts enforce rules and overwrite content if it deviates. These are realized in the generic\_update script (see below).
- **Manual content check.** Before the release, semantic content and the integrity of refresh is compared to the current version of the Vocabularies and delta is checked by the team against a number of criteria and conventions.
- **Assessment of compliance with principles.** We assess comprehensive coverage, predefined domains, unique standard concept and other Vocabularies' principles.

## Quality control scripts

### 1. Intermediate checks

These checks are performed at the stage of processing (normalizing) of the source vocabularies. They are conducted on stage tables (such as CONCEPT\_STAGE and CONCEPT\_RELATIONSHIP\_STAGE). Additionally, drug vocabularies undergo tests on the stage of input tables (such as DRUG\_CONCEPT\_STAGE and INTERNAL\_RELATIONSHIP\_STAGE).

#### 1.1. Input table checks

Input table checks include the following scripts:

- [input\_QA\_integratable\_E.sql](https://github.com/OHDSI/Vocabulary-v5.0/blob/master/working/input_QA_integratable_E.sql) (errors, should be fixed; query must return nothing)
- [input\_QA\_integratable\_W.sql](https://github.com/OHDSI/Vocabulary-v5.0/blob/master/working/input_QA_integratable_W.sql) (warnings, should be inspected)
- [drug\_stage\_tables\_QA.sql](https://github.com/OHDSI/Vocabulary-v5.0/blob/master/working/drug_stage_tables_QA.sql)(contain some of the useful checks, should be inspected)

These queries are checking conformance and integrity of the input, such as:

- Dosages without units.
- Ingredients without doses.
- Doses above 1 mg/mg or 1000 mg/mL.
- Solid forms (e.g. tablets and capsules) containing liquid doses.
- Ingredients used as brand names (Clopidogrel/Aspirin or Ibuprofen and Codeine).
- Undermapping of attributes leading to duplications.

 #### 1.2. Stage table checks: script "check\_stage\_table"

[This script](https://github.com/OHDSI/Vocabulary-v5.0/blob/master/working/packages/QA_TESTS/create_qa_tests.sql#L623) has 46 conformance checks, _each of which must pass_ before moving to the next step:

**Table CONCEPT\_RELATIONSHIP\_STAGE**

1. A vocabulary\_id is used, that is not defined by the "Set Latest Update" function.
2. Valid\_start\_date is missing.
3. Valid\_end\_date is missing.
4. Invalid\_reason logic doesn't match the actual valid\_end\_date (2 conditions are controlled: concept valid and invalidated).
5. Valid\_end\_date \< valid\_start\_date logical error.
6. Valid\_start\_date is not converted to a day precision.
7. Valid\_end\_date is not converted to a day precision.
8. Wrong (other than "D") value for invalid\_reason.
9. Concept\_code\_1 is empty.
10. Concept\_code\_2 is empty.
11. The concept (concept\_code\_1 / vocabulary\_id\_1 pair) is missing from the basic/stage concept table.
12. The concept (concept\_code\_2 / vocabulary\_id\_2 pair) is missing from the basic/stage concept table.
13. Vocabulary\_id\_1 is missing from the reference table.
14. Vocabulary\_id\_2 is missing from the reference table.
15. Relationship\_id is missing from the reference table.
16. Valid\_start\_date is greater than the current date.
17. Valid\_start\_date is before a lover limit (1900 Jan 1st).
18. Duplicated rows of the same source and target concepts linked by the same relationship type (dates are ignored)

**Table CONCEPT\_STAGE**

1. A vocabulary\_id is used, that is not defined by the "Set Latest Update" function.
2. Vocabulary\_id is missing from the reference table.
3. Valid\_end\_date \< valid\_start\_date logical error that won't be addressed by the "Generic update" function by the latest\_update variable rule.
4. Wrong (other than "D" or "U") value for invalid\_reason.
5. Valid\_start\_date is not converted to a day precision.
6. Valid\_end\_date is not converted to a day precision.
7. Invalid\_reason logic doesn't match the actual valid\_end\_date
8. Domain\_id is missing from the reference table.
9. Concept\_class\_id is missing from the reference table.
10. Wrong (other than "S" or "C") value for standard\_concept.
11. Valid\_start\_date is missing.
12. Valid\_end\_date is missing.
13. Valid\_start\_date is before a lover limit (1900 Jan 1st).
14. Concept\_name is missing.
15. Concept\_code is missing.
16. Concept\_name is not trimmed for excessive characters.
17. Concept\_code is not trimmed for excessive characters.
18. Duplicated rows of the same concept\_code and vocabulary\_id.

**Table CONCEPT\_SYNONYM\_STAGE**

1. A vocabulary\_id is used, that is not defined by the "Set Latest Update" function.
2. Vocabulary\_id is missing from the reference table.
3. Synonym\_name is missing.
4. Synonym\_concept\_code is missing.
5. The concept (synonym\_concept\_code / synonym\_vocabulary\_id pair) is missing from the basic/stage concept table.
6. Synonym\_name is not trimmed for excessive characters.
7. Synonym\_concept\_code is not trimmed for excessive characters.
8. Language\_concept\_id is missing from the concept table.

**Table PACK\_CONTENT\_STAGE**

1. Duplicated rows of the same concept\_code, pack\_vocabulary\_id, drug\_concept\_code, drug\_vocabulary\_id and amount.

**Table DRUG\_STRENGTH\_STAGE**

1. Duplicated rows of the same drug\_concept\_code, vocabulary\_id\_1, ingredient\_concept\_code, vocabulary\_id\_2 and amount\_value.


### 2. Final checks: script "get\_checks"

[Final checks](https://github.com/OHDSI/Vocabulary-v5.0/blob/master/working/packages/QA_TESTS/create_qa_tests.sql#L211) are performed before the release of basic tables (CONCEPT, CONCEPT\_RELATIONSHIP, etc.) occurs and must pass for content to be transferred to production schema and released.

Script get\_checks contains conformance and logic (integrity) checks.

1. Relationship cycle between two concepts (for "Maps to" it covers cycle between any number of concepts).
2. Opposing relationships between same pair of concepts.
3. Relationships without their reverse counterpart.
4. "Maps to" to invalid concept.
5. Replacement relationships to deprecated concept.
6. Direct and reverse mappings are not same.
7. Valid\_end\_date = '12/31/2099' and invalid\_reason is not null for relationships and concepts.
8. Invalid\_reason is null and valid\_end\_date!='12/31/2099' for relationships and concepts.
9. Valid\_start\_date \> current\_date for relationships and more than 15 years from the date of source vocabulary release for concepts (to accommodate NDC and HCPCS).
10. One concept has multiple replacements.
11. Concept\_code = 'OMOP generated' for OMOP-built concepts (should be OMOP+sequence).
12. Duplicate 'OMOP generated' concepts.
13. More than one standard concept with the same name in 'OMOP Extension' vocabulary.

One check is disabled (more than one standard concept with the same name in RxNorm and RxNorm Extension).

## Quality enforcing scripts

Generic update script, apart from integrating staged vocabularies into the existing base, enforces rules and conventions, potentially overwriting incorrect information. As content is moved, it carries out the following functions:

1. Clean up the concept\_id in the stage tables (concept\_stage, concept\_relationship\_stage, concept\_synonym\_stage).
2. Force concepts with valid\_end\_date of 2099-12-31 to invalid status.
3. Force invalid concepts to non-Standard status.
4. Copy concept\_id from basic to stage concept table for already existing concepts.
5. Clean up Concept name from double space, carriage return, newline, vertical tab, feed, long dash, trailing escape.
6. Clean up synonym\_name from double space, carriage return, newline, vertical tab, feed, long dash, trailing escape.
7. Update (overwrite) concept details of existing concepts from the concept\_stage table for concept\_name, domain\_id, concept\_class\_id, standard\_concept, valid\_end\_date, invalid\_reason fields, and the valid\_start\_date unless there is a latest\_update variable placeholder.
8. For full replacement vocabularies, deprecate (make non\_Standard and set valid\_end\_date) concepts that are missing from the concept\_stage table.
9. Set a valid\_end\_date for concepts that are missing from the CONCEPT\_STAGE table (only applied for deprecated but still standard (so-called "zombie") concepts.
10. Transfer content from stage to basic tables in DevV5 (concepts, relationships and synonyms).
11. Generating new concept\_id for new records.
12. Deprecate missing concepts and relationships.
13. Deprecate relationship records to deprecated concepts.
14. Create "Maps to" itself for Standard concepts.
15. Create reverse relationship records unless they exist.
16. Update valid\_end\_date: place today's date or the date from latest\_update, or 2099-12-31 to active concepts.

## Manual content checks

These checks require subject matter expertise and ensure semantic quality. There are 17 general and some vocabulary-specific checks: 52 for the ICD10 family, 16 for RxNorm, 11 for SNOMED and 3 for LOINC). For efficiency, a corpus of concepts is sorted by the fields standard\_concept, concept\_class\_id, vocabulary\_id and domain\_id as these often represent logical groups and analytical use cases and checked for correct assignment to these attributes.

1. **Duplicate concepts.**

This check retrieves the list of concepts with the same name as an existing one. This may indicate that the source vocabulary is wrongly processed or has duplicate content.

2. **Concepts changing domain.**

In this step the domain\_id of concepts is checked for correctness and compliance with current conventions and approaches. Domain changes may be justified by multiple reasons:

- Based on domain of the target concept,
- Source hierarchy change,
- Manual curation of the content by the vocabulary team,
- domain assigning script change or its unexpected behavior.

3. **Domain of newly added concepts.**

These are checked for plausibility and compliance with conventions and approaches. Domain assignments may be based on:

- Domain of the target concept and script logic on top of that,
- Source hierarchy,
- Manual curation of the content by the vocabulary folks,
- Hardcoded.

4. **Concepts changing name.**

Name changes are sorted by similarity between old and new to prioritize the more significant changes and, depending on the volume of content, for defining a review threshold. Significant or structural changes in concept semantics are not allowed and may indicate code reuse by the source or a flaw in source name processing. Minor changes and alteration in the precision are allowed.

5. **Concepts changing synonyms.**

Similar to the concept\_name, significant changes in synonym\_name semantics are not allowed and may indicate code reuse by the source. Structural changes or significant changes in the content volume (synonyms of additional language or property) may indicate a flaw in synonym processing. Minor changes and alteration in the precision are allowed. This check also makes sure concepts do not change their concept\_code or concept\_id, while keeping the concept\_synonym\_name largely the same.

6. **Concepts changing concept\_code and concept\_id.**

This check makes sure concepts do not change their concept\_code or concept\_id, while keeping the concept\_name or concept\_synonym\_name largely the same.

7. **New concepts lacking mapping.**

This check reviews new concepts that lack "Maps to" links to Standard concepts, which may represent multiple scenarios:

- Some concepts do not require "Maps to" links because they generally have no standard representation, such as drug brand names, drug forms, etc.,
- Some concepts are not yet represented in their standard counterparts, such as new drugs or vaccines where concepts from an authoritative source such as RxNorm or CVX are awaiting an update,
- Newly deprecated concepts that are OMOP-generated need no replacement,
- Ill-designed concepts from authoritative sources such as SNOMED cannot be explicitly mapped to any other standard target.

8. **New concepts and their mapping ("Maps to", "Maps to value").**

This check focusses on the completeness of content and alignment of the use cases and mapping scenario:

- Mapping to self,
- Mapping within vocabulary or to concepts in other vocabularies.

9. **Concepts changing their mapping ("Maps to", 'Maps to value').**

This could include possible scenarios:

- The mapping has changed,
- The mapping presented before, but is missing now,
- There is mapping present in one but absent in the other,
- Multiple "Maps to" or 'Maps to value' links,
- Frequent target concept.

10. **Concepts lacking hierarchical "Is a" relationships.**

There could be multiple scenarios for this scenario:

- Non-standard concepts
- Standard concepts of a source vocabulary that does not provide hierarchical links and there is no manual hierarchy construction program, such as for devices or procedures,
- Concepts of concept classes that cannot be hierarchically linked, such as units, methods, scales,
- Top level concepts.

11. **Concepts changed their hierarchical "Is a" relationships.**

This could include different scenarios:

- Ancestor(s) have changed,
- Ancestor(s) are present in one version, absent in another,
- Ancestor(s) are present before, but is missing now,
- Multiple "Is a" links,
- Too frequent ancestor concept.

12. **Concepts with 1-to-many "Maps to" mappings.**

This could include multiple scenarios:

- Source complex concepts are split up and mapped over to multiple targets,
- Oxygen-containing devices are mapped to itself and oxygen ingredient.

13. **Concepts became non-standard with no replacement mapping.**

This could include multiple scenarios:

- Source vocabularies generally do not provide update concepts for deprecated ones,
- Deprecated concepts that are deprecated but still valid (so-called "zombie" concepts), where this is tolerated,
- Concepts that were previously wrongly designed by the source (e.g. SNOMED) are now deprecated and no useful replacement can be had.

14. **Concepts are presented in CRM with "Maps to" link but end up with no valid "Maps to" in basic tables.**

This check controls that concepts that are manually mapped within the CONCEPT\_RELATIONSHIP\_MANUAL table have Standard target concepts, and links are properly processed by the vocabulary machinery.

15. **Mapping of vaccines.**

Because mapping of vaccines is complex a full manual review is needed. Vaccines have attributes other drugs do not have, such as causal agent, specific strains or year.

16. **Mapping of COVID-19 concepts.**

 This check retrieves the mapping of COVID-19 concepts to Standard targets.

 Because of mapping complexity and trickiness, and depending on the way the mappings were produced, full manual review may be needed.

17. **Concepts have replacement links but miss "Maps to" link.**

This check controls that all replacement links are repeated with the "Maps to" link that are used in ETL.

Now it's not resolved in SNOMED and some other places and requires additional attention. Review p.5 of "What's New" chapter [here](https://github.com/OHDSI/Vocabulary-v5.0/releases/tag/v20220829_1661776786).

## Quality Reports

Along with quality assurance and control, we assess compliance of the OHDSI Vocabularies with the set of pre-defined [principles](https://github.com/OHDSI/Vocabulary-v5.0/wiki/Introduction#principles). We published associated reports with each release. More details can be found [here](https://github.com/OHDSI/Vocabulary-v5.0/wiki/Quality-Management-System-reports).