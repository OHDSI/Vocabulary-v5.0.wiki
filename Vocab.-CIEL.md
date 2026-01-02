# CIEL

The **CIEL (Columbia International eHealth Laboratory)** vocabulary is an open-source standardized terminology originally developed to support healthcare in low- and middle-income countries. The CIEL concept dictionary contains over **55,000** medical concepts, including diagnoses, procedures, medications, laboratory tests, and observable findings, and maps these to international standard coding systems such as **ICD-10-WHO**, **SNOMED CT**, **LOINC**, and **RxNorm**. CIEL was created around **2010** at **Columbia University’s Earth Institute** by [**Andrew S. Kanter**](https://www.ohdsi.org/who-we-are/collaborators/andrew-s-kanter/) to unify data collection for the [**Millennium Villages Project**](https://en.wikipedia.org/wiki/Millennium_Villages_Project) in multiple African countries. It has since become the core terminology for the **OpenMRS** electronic health record platform and is used in more than **40 countries** globally. It is now a **Digital Public Good** and a **Content Global Good** by **Digital Square**. CIEL’s primary purpose is to provide a clinician-friendly, multilingual concept dictionary that facilitates local data capture while bridging to standard vocabularies for interoperability. After the initial Millennium Villages Project, CIEL focused on supporting the broader OpenMRS community, incorporating new concept requests from partners (e.g., Partners In Health, MSF) and releasing updated versions of the dictionary on a monthly basis.

## Sources

The source data for the CIEL vocabulary is obtained via the [**Open Concept Lab (OCL)**](https://app.openconceptlab.org/#/orgs/CIEL/), which serves as the primary distribution platform for CIEL. The CIEL dictionary is published on OCL’s terminology service (accessible through the **OCL Online API** and web interface). The OHDSI vocabulary build process uses OCL’s **REST APIs** to fetch the latest CIEL release from the OCL repository. OCL integration simplifies data acquisition: instead of manual file downloads, the pipeline can programmatically retrieve all concepts and their metadata. Source tables include:
- `ciel_concepts` - core concept metadata (IDs, class, locale, retired flags, versions)
- `ciel_concept_names` - multilingual names, name types, locales
- `ciel_concept_retired_history` - retirement history and version metadata
- `ciel_mappings` - CIEL mappings to external vocabularies, mapping types, retired flags
- `ciel_source_versions` - version labels such as `v2025-11-20`

For implementation details, see the CIEL subfolder `source_load` in the OHDSI Vocabulary GitHub repository.

## Transformation

Once the CIEL source data is obtained, it undergoes a transformation. This transformation is implemented in the OHDSI Vocabulary repository’s load scripts (see the [CIEL folder](https://github.com/OHDSI/Vocabulary-v5.0/tree/master/CIEL) in the GitHub repository).

## Concept Names  
- Primary concept_name is derived from ciel_concepts.display_name (English), normalized via [vocabulary_pack.CutConceptName()](https://github.com/OHDSI/Vocabulary-v5.0/blob/master/working/packages/vocabulary_pack/CutConceptName.sql) and whitespace cleanup.  
- CIEL concepts must have at least one `FULLY_SPECIFIED` name and from `ciel_concepts.display_locale = 'en'`, otherwise they are excluded from the snapshot.
- To handle **duplicate names** and **retired variants**, the loader:  
    - Normalizes names and detects whether a normalized name has any active (non-retired) record in the current snapshot.  
    - Uses this information to mark certain retired concepts with invalid_reason = 'U' (retired, but an active twin exists with the same normalized name).  
- Additional names (including translations and alternate English labels) are loaded into concept_synonym_stage.  
- Only selected name types (`FULLY_SPECIFIED`, `SHORT`, or `<BLANK>` name_type) are treated as synonyms; index terms are not loaded.  
- Synonyms are de-duplicated and associated with a **language concept** using a mapping from CIEL locale codes to OMOP Language concepts (e.g., en, es, fr, id, etc.).  

## Concept Code  
- OMOP concept_code for CIEL is exactly the CIEL concept ID (`ciel_concepts.id` cast to VARCHAR).  
- Codes are stable across releases.  
- Earlier validity ranges for codes that already exist in OMOP are preserved by:  
    - Looking up the minimum historical `valid_start_date` per concept_code in the existing concept table.  
    - Reusing that date in the new snapshot to retain longitudinal consistency.  
- Newly introduced CIEL codes derive their `valid_start_date` from the parsed source version (`latest_source_version` if it looks like vYYYY-MM-DD) or from `pulled_at` as a fallback.  

## Standard Concepts  
All CIEL concepts are currently treated as non-standard in OMOP. CIEL acts purely as a source vocabulary that maps to existing standard concepts from OHDSI Standardized Vocabularies (SNOMED, RxNorm, LOINC, etc.).  

## Validity  
Validity of CIEL concepts is defined by `ciel_concepts.retired` field. If it is `TRUE`, then concept gets deprecated (invalid_reason = ‘D’), if `FALSE` - concept is valid and active (invalid_reason IS NULL). Updated concepts (invalid_reason = ‘U’) as for now supported via loading process only for name duplicates and not provided by CIEL via API yet.  

## Concept Classes  
CIEL’s source concept_class values are mapped into OMOP concept_class_id with minimal but necessary normalization:  
- Direct reuse:  
    - Diagnosis, Finding, Symptom, Symptom/Finding, Test, LabSet, Question, Misc, Misc Order, Program, State, Workflow, Organism, Specimen, Units of Measure, Medical supply, Frequency, Drug, MedSet, Drug form, Anatomy, InteractSet.  
- Length/normalization adjustments:  
    - Aggregate Measurement → Aggregate Meas  
    - Radiology/Imaging Procedure → Radiology  
    - Pharmacologic Drug Class → Drug Class  
    - InteractSet → Drug Class (treated as a type of drug grouping)  
The goal is to preserve CIEL semantics while respecting OMOP’s length and naming conventions.  

## Domains  
Domains are derived from CIEL concept classes using explicit rules in the vocabulary load process:  

| Domain ID | CIEL Concept Class | Count |
|--------------------|---------------------------------------------------------------------------|--------|
| Condition | Diagnosis; Finding; Symptom; Symptom/Finding | 40,480 |
| Drug | Drug; MedSet; Pharmacologic Drug Class; Drug form; InteractSet | 8,757 |
| Observation | Question; ConvSet; Misc; Misc Order; Workflow; State; Program; Organism | 5,057 |
| Procedure | Procedure; Radiology/Imaging Procedure | 2,017 |
| Measurement | Test; LabSet; Aggregate Measurement | 1,423 |
| Spec Anatomic Site | Anatomy | 447 |
| Unit | Units of Measure | 53 |
| Device | Medical supply | 47 |
| Meas Value | Frequency | 35 |
| Specimen | Specimen | 32 |

## Concept Relationships  

CIEL concepts in OMOP do not participate in hierarchical relationships: there are no CIEL-CIEL `Is a / Subsumes` links, and CIEL concepts do not appear as ancestors or descendants in the **CONCEPT_ANCESTOR** table. Their only role in OMOP currently is as non-Standard sources that map to Standard concepts via `Maps to / Mapped from` in the **CONCEPT_RELATIONSHIP** table.

### **Mapping Sources**

Most mappings originate from the CIEL master mapping repository, curated on the CIEL side (primarily by Andrew S. Kanter and colleagues). This repository provides CIEL to target links with explicit relationship types (`map_type`). For OMOP transformation, only three `map_type` values are consumed:  
- `SAME-AS` - intended strict equivalence between the CIEL concept and the target code; treated as the highest-confidence signal and preferred wherever available.  
- `NARROWER-THAN` - the CIEL concept is more specific than the target (IS-A child of the target); used when no suitable `SAME-AS` exists, often driving post-coordinated or multi-target mappings.  
- `BROADER-THAN` - the CIEL concept is more general than the target or represents a “one of these” fuzzy set when multiple targets are listed; used only as a fallback when neither `SAME-AS` nor `NARROWER-THAN` is available, reflecting more approximate mappings (with some exceptions).  
> All other CIEL `map_type` values are not used for OMOP transformation and are skipped, including:  
> - `Q-AND-A` - question/answer-style associations.  
> - `CONCEPT-SET` - OpenMRS-specific grouping semantics.  
> - Attribute-style links: `Associated procedure`, `Associated morphology`, `Associated with`, `Associated finding`, `Finding site`, `Laterality`, `Causative agent`, `Direct device`, `Subject of information`, `Interprets`.  

The mappings are algorithmically processed, ranked, and filtered via [`maps_for_load_stage.sql`](https://github.com/OHDSI/Vocabulary-v5.0/tree/master/CIEL/maps_for_load_stage_README.md). The result of this inference and prioritization is a canonical set of OMOP relationships (`Maps to`, `Maps to value`) stored in the **CONCEPT_RELATIONSHIP** table.

### **CIEL to Standard Map**

CIEL concepts are non-Standard concepts and therefore are mapped to standard concepts through records in the **CONCEPT_RELATIONSHIP** table. Most of the target standard concepts are in the **Condition** domain (**64.31 %**), but some of CIEL concepts get mapped to **Drug** (**17.4 %**), **Observation** (**10.4%**), **Procedure** (**3.42%**), **Measurement** (**2.46%**), and other domains.

| **Target Domain ID** | **Number of CIEL Codes** |
|---------------------------|--------------------------|
| Condition | 36,950 |
| Drug | 10,021 |
| Observation | 5,974 |
| Procedure | 1,965 |
| Measurement | 1,416 |
| Meas Value | 360 |
| Spec Anatomic Site | 295 |
| Geography | 183 |
| Device | 116 |
| Specimen | 33 |
| Unit | 32 |
| Provider | 29 |
| Language | 28 |
| Relationship | 24 |
| Route | 20 |
| Race | 5 |
| Gender | 2 |
| Note | 2 |
| Total | 57,455 |

Most mappings represent straightforward one-to-one equivalence between CIEL concepts and OMOP Standard Concepts. However, a substantial subset of CIEL content is **pre-coordinated**, i.e., concepts that bundle multiple semantic components (for example, composite or syndromic diagnoses, combination drugs, and multi-drug regimens), or that embed additional logical qualifiers such as explicit negation, historical context (“history of …” without a precise time reference), statements about persons other than the index patient (e.g., family history), laboratory result assertions, and combined mother-child clinical states. That is why such CIEL concepts are handled in two main ways:
- **Canonical post-coordinated expressions**, where the source concept is represented by a combination of a primary `Maps to` target (e.g., the clinical observation concept or measurement) and one or more `Maps to value` targets (e.g., the result, qualifier, or context).
- **Multi-target (1-to-many) mappings**, where several `Maps to` relationships jointly encode different semantic components of the original concept (for example, several conditions reflecting composite diagnosis, a condition plus a contextual qualifier, or a drug plus a regimen component). In these cases, the full meaning is intended to be the conjunction of all mapped Standard Concepts.

Because of CIEL naming conventions, where “A AND B” in the term text (primarily carried over from ICD and other administrative concepts) can sometimes semantically mean “A OR B,” some multi-component concepts are not decomposed into separate A and B mappings. Instead, they are “mapped uphill” to a higher-level Standard Concept* that subsumes both A and B. This is a deliberate generalization, not post-coordination, and avoids over-stating precision that is not really present in the source.

| **Direction** | **Description** | **Counts** |
|---------------------|------------------------------------------------------|-----------:|
| 1-to-1 mapping | equivalence | 49,228 |
| 1-to-many mapping | canonical post-coordinated (Maps to + Maps to value) | 343 |
| 1-to-many mapping | multi-target (several Maps to) | 4,224 |

The post-coordination patterns and multi-target mappings used to represent complex CIEL concepts are described in more detail in the next section.

### **Post-coordination and Complex CIEL Mappings**

Some CIEL concepts cannot be represented by a single OMOP Standard Concept without loss of meaning. For these cases, the CIEL to OMOP mapping uses **post-coordination**, where one CIEL concept is expressed as a combination of multiple OMOP concepts that must be interpreted together. We treat mappings as post-coordinated when a single CIEL source concept is represented by more than one OMOP Standard Concept, and all of these targets are intended to jointly express the semantics of the original CIEL concept (i.e., the targets are conjunctive components, not alternatives).

#### **Patterns treated as post-coordination**

##### **1. Explicit post-coordination: `Maps to` + `Maps to value`**

- A single source_code has:
    - one relationship with relationship_id = `Maps to`, and
    - at least one relationship with relationship_id = `Maps to value`.
- The `Maps to` row carries the “core” concept (e.g., measurement or observation), while `Maps to value` adds a value, qualifier, or context (e.g., result value, severity, presence/absence).  
- All rows for that source_code are meant to be applied together to reconstruct the full meaning of the CIEL concept.  
- This is the canonical OMOP pattern for explicit post-coordination.

| source_code | source_name | source_vocabulary_id | relationship_id | target_concept_id | target_concept_code | target_concept_name | target_domain | target_vocabulary_id |
|------------|-------------------------------------|----------------------|-----------------|------------------|---------------------|--------------------------------------|--------------|----------------------|
| 155042 | allergy to meropenem | CIEL | Maps to | 439224 | 416098002 | Allergy to drug | Observation | SNOMED |
| 155042 | allergy to meropenem | CIEL | Maps to value | 1709170 | 29561 | meropenem | Drug | RxNorm |
| 167717 | CD4 count less than or equal to 200 | CIEL | Maps to | 4209260 | 313660005 | Absolute CD4 count procedure | Measurement | SNOMED |
| 167717 | CD4 count less than or equal to 200 | CIEL | Maps to value | 4083207 | 281300000 | Below reference range | Meas Value | SNOMED |

##### **2. Implicit post-coordination: compositional multi-target `Maps to`**

- A single source_code has multiple relationships with relationship_id = `Maps to`, and no `Maps to value` rows, but each target encodes a different semantic axis that is required for the full meaning.  
- Typical examples:  
1. **State A + State B + State C**

| source_code | source_name | source_vocabulary_id | relationship_id | target_concept_id | target_concept_code | target_concept_name | target_domain | target_vocabulary_id |
|------------|----------------------------------------------------------------------------------------------|----------------------|-----------------|------------------|---------------------|---------------------------------------------------------------|--------------|----------------------|
| 143290 | Cortex laceration with open intracranial wound and moderate loss of consciousness (1-24 Hours) | CIEL | Maps to | 4133017 | 127300000 | Traumatic brain injury with moderate loss of consciousness | Condition | SNOMED |
| 143290 | Cortex laceration with open intracranial wound and moderate loss of consciousness (1-24 Hours) | CIEL | Maps to | 442114 | 41870008 | Cortex laceration with open intracranial wound AND loss of consciousness | Condition | SNOMED |
| 143290 | Cortex laceration with open intracranial wound and moderate loss of consciousness (1-24 Hours) | CIEL | Maps to | 381966 | 40863000 | Moderate loss of consciousness | Observation | SNOMED |

2. **Condition + qualifier** (e.g., chronic / acute, severity).

| source_code | source_name | source_vocabulary_id | relationship_id | target_concept_id | target_concept_code | target_concept_name | target_domain | target_vocabulary_id |
|------------:|----------------|----------------------|-----------------|------------------:|---------------------|---------------------|--------------|----------------------|
| 163485 | Acute dyspnea | CIEL | Maps to | 443883 | 2704003 | Acute disease | Condition | SNOMED |
| 163485 | Acute dyspnea | CIEL | Maps to | 312437 | 267036007 | Dyspnea | Condition | SNOMED |

3. **Condition + context** (e.g., pregnancy, neonatal status).

| source_code | source_name | source_vocabulary_id | relationship_id | target_concept_id | target_concept_code | target_concept_name | target_domain | target_vocabulary_id |
|------------|--------------------------------------------------------------------|----------------------|-----------------|------------------|---------------------|--------------------------------|--------------|----------------------|
| 110948 | Carcinoma of Colon, Duke's D | CIEL | Maps to | 4149847 | 269533000 | Carcinoma of colon | Condition | SNOMED |
| 110948 | Carcinoma of Colon, Duke's D | CIEL | Maps to | 4192886 | 394943000 | Dukes stage D | Condition | SNOMED |
| 134598 | Maternal hypotension syndrome - delivered with postnatal problem | CIEL | Maps to | 443404 | 362973001 | Disorder of puerperium | Condition | SNOMED |
| 134598 | Maternal hypotension syndrome - delivered with postnatal problem | CIEL | Maps to | 433260 | 289256000 | Mother delivered | Condition | SNOMED |
| 134598 | Maternal hypotension syndrome - delivered with postnatal problem | CIEL | Maps to | 314432 | 88887003 | Maternal hypotension syndrome | Condition | SNOMED |

- All mapped targets are intended as **conjunctive components**, not as alternatives.  
- These cases are also treated as post-coordination, even though technically represented as multiple **Maps to** rows.

#### **Patterns not classified as post-coordination**

For clarity, the following mapping patterns are not treated as post-coordination, even if more than one mapping row exists in the source:

##### **1. Uphill generalization to a shared ancestor**

CIEL “A AND/OR B” concepts, or other composite concepts, mapped deliberately to a higher-level Standard Concept(s) that subsumes both A and B.  
The mapping result is still a target concept(s), representing a generalized category; therefore, it is not classified as post-coordination.  
In many of these cases, CIEL naming conventions (e.g., “A AND B” that semantically behaves more like “A OR B”) motivate mapping to a shared ancestor instead of splitting into separate A and B targets.

| source_code | source_name | source_vocabulary_id | relationship_id | target_concept_id | target_concept_code | target_concept_name | target_domain | target_vocabulary_id |
|------------|------------------------------------------|----------------------|-----------------|------------------|---------------------|-------------------------------------------------------|--------------|----------------------|
| 136108 | Late Effect of Burn of Wrist and/or Hand | CIEL | Maps to | 4047563 | 134424008 | Disorder due to and following burn of upper limb | Condition | SNOMED |

##### **2. Ambiguous or alternative mappings**

Situations where multiple `Maps to` rows exist for the same **source_code**, but they represent alternatives (candidate targets) rather than intended components of a combined expression. These should be resolved by manual curation and downstream QA, and should not be interpreted as post-coordination patterns.

## **Instructions for ETL**

All CIEL concepts in OMOP are non-Standard. This means they must always be converted to OMOP Standard Concepts using the **CONCEPT_RELATIONSHIP** table via `Maps to` and, where applicable, `Maps to value` relationships.  
At a high level, ETL should follow these steps:

### **1. Resolve CIEL to Standard concepts**

Join the source CIEL code to **CONCEPT** on `vocabulary_id = 'CIEL'` and `concept_code = <CIEL code>`.  
From that CIEL concept, resolve all active mappings in **CONCEPT_RELATIONSHIP** with:
- `relationship_id` IN (`Maps to`, `Maps to value`)
- `invalid_reason` IS NULL

### **2. Populate primary `_concept_id` columns from `Maps to`**

For each resolved `Maps to` target, use the target **Standard Concept** as the primary concept in the appropriate clinical table, based on its **domain_id**:
- Condition → `CONDITION_OCCURRENCE.condition_concept_id`
- Procedure → `PROCEDURE_OCCURRENCE.procedure_concept_id`
- Drug → `DRUG_EXPOSURE.drug_concept_id`
- Observation → `OBSERVATION.observation_concept_id`
- Measurement → `MEASUREMENT.measurement_concept_id`
- Other clinical domains (e.g. Specimen, Device, Spec Anatomic Site) → use the corresponding domain table and primary concept column.

Do not use the CIEL domain for table choice; always use the **target** Standard Concept domain.

### **3. Handle `Maps to value` as `value_as_concept_id`**

For concepts represented as post-coordinated `Maps to` + `Maps to value`:  
- The `Maps to` target provides the clinical concept (e.g., “HIV test,” “Pregnant,” “Family history of diabetes”) and should populate:
    - `observation_concept_id` in OBSERVATION, or
    - `measurement_concept_id` in MEASUREMENT, depending on **domain_id**.
- The `Maps to value` target(s) provide the qualifier or result and should populate:
    - `value_as_concept_id` in the same row (e.g., “Positive,” “Negative,” “Present,” “Absent,” specific category or qualifier).
- For numeric results (e.g., lab values), the ETL should still rely on the Standard Measurement concept (`measurement_concept_id`) and populate `value_as_number / unit_concept_id` from the source data, while using `Maps to value` only for categorical/ordinal results or qualifiers where present.

### **4. Handle 1-to-1 vs 1-to-many mappings**

#### **1-to-1 mappings**

- A CIEL concept with a single `Maps to` target results in **one** record in the appropriate OMOP table.

#### **1-to-many mappings (multiple `Maps to`)**

- A single CIEL code may map to **several** Standard Concepts (e.g., composite diagnosis, drug + regimen, condition + context).  
- In such cases, the ETL should normally create **separate rows** in the relevant domain tables, each with the same person/visit/date context, unless the local use case has a specific pattern (e.g., one measurement with multiple qualifiers vs. multiple distinct measurements).  
- The intended semantics for these 1-to-many `Maps to` sets is conjunctive: all mapped Standard Concepts jointly represent the meaning of the original CIEL concept.

In summary, ETL implementations should always:
- Use CIEL concepts only as **source identifiers**, never as Standard targets.
- Drive table choice and `*_concept_id` assignment from the **target** Standard Concept’s **domain_id**.
- Use `Maps to value` to populate `value_as_concept_id` (and, where appropriate, other value fields) in OBSERVATION/MEASUREMENT.
- Correctly expand or preserve 1-to-many mappings so that composite CIEL concepts are fully represented in the OMOP CDM.

## **Hierarchy**

CIEL vocabulary does not define its own internal hierarchy and is not linked into any external hierarchical structure. In OMOP, all CIEL concepts are non-Standard, so they do not participate in the **CONCEPT_ANCESTOR** hierarchy.