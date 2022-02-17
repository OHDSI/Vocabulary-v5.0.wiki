# Introduction
The variety of available data standards/sources exhibits the entities' semantics in different manners. The most common types of semantics reflexion utilized by ontologies are _Precoordination_  and _Postcoordination_.

# Precoordination  
The approach allows to code the complex multiaxial terms as 1 and the only explicit concept. The approach is widely used by SNOMED:

|example|concept_id|concept_code|concept_name|concept_class_id|standard_concept|invalid_reason|domain_id|vocabulary_id|
| -----------| ----------- | ----------- |-----------| ----------- |----------- |----------- |----------- |----------- |
ALK+NSCLC|3654352|830151004|Anaplastic lymphoma kinase fusion oncogene positive non-small cell lung cancer|Clinical Finding|Standard|Valid|Condition|SNOMED
CRP elevation|37108742|119971000119104|Elevated C-reactive protein|Clinical Finding|Standard|Valid|Condition|SNOMED
Heritable PAH BMPR2-mutated |44783619|697899000|Heritable pulmonary arterial hypertension due to BMPR2 mutation|Clinical Finding|Standard|Valid|Condition|SNOMED

# Postcordiantion
The approach allows coding the complex terms as a combination of several facts/concepts. The approach may have several representations: 
* a) the creation of pairs of originally independent facts, which occur at the same timepoint 
* b) the creation of dependent pairs such as questions and answers (for laboratory test results, questionnaires). 

|example|concept_id|concept_code|concept_name|concept_class_id|standard_concept|invalid_reason|domain_id|vocabulary_id|entity type|depedency type
| -----------| ----------- | ----------- |-----------| ----------- |----------- |----------- |----------- |----------- |----------- |----------- |
ALK+NSCLC|4115276|254637007|Non-small cell lung cancer|Clinical Finding|Standard|Valid|Condition|SNOMED|fact#1|
ALK+NSCLC|35976974|OMOP4997539|EML4-ALK Gene Fusion measurement|DNA Variant|Standard|Valid|Measurement|OMOP Genomic|fact#2|Q
ALK+NSCLC|4126681|260373001|Detected|Qualifier Value|Standard|Valid|Meas Value|SNOMED|fact#2.1|A
CRP elevation|46234770|76485-2|C reactive protein [Moles/volume] in Serum or Plasma|Lab Test|Standard|Valid|Measurement|LOINC|fact#1|Q
CRP elevation|1620380|LA32146-5|Elevated|Answer|Standard|Valid|Meas Value|LOINC|fact#2.1|A
Heritable PAH BMPR2-mutated |44783618|697897003|Heritable pulmonary arterial hypertension|Clinical Finding|Standard|Valid|Condition|SNOMED|fact#1|
Heritable PAH BMPR2-mutated |35948163|1078|BMPR2 (bone morphogenetic protein receptor type 2) gene variant measurement|Genetic Variation|Standard|Valid|Measurement|OMOP Genomic|fact#2|Q
Heritable PAH BMPR2-mutated |4205432|55446002|Genetic mutation|Clinical Finding|Standard|Valid|Condition|SNOMED|fact#2.1|A

