# Introduction
The variety of available data standards/sources exhibits the entities' semantics in different manners. The most common types of semantics reflexion utilized by ontologies are _Pre_coordination  and _Post_coordination.

# Precoordination  
The approach allows to code the complex multiaxial terms as 1 and the only explicit concept. The approach is widely used by SNOMED:

|concept_id|concept_code|concept_name|concept_class_id|standard_concept|invalid_reason|domain_id|vocabulary_id|
| ----------- | ----------- |-----------| ----------- |----------- |----------- |----------- |----------- |
44783619|697899000|Heritable pulmonary arterial hypertension due to BMPR2 mutation|Clinical Finding|Standard|Valid|Condition|SNOMED
3654352|830151004|Anaplastic lymphoma kinase fusion oncogene positive non-small cell lung cancer|Clinical Finding|Standard|Valid|Condition|SNOMED
37108742|119971000119104|Elevated C-reactive protein|Clinical Finding|Standard|Valid|Condition|SNOMED

# Postcordiantion
The approach allows coding the complex terms as a combination of several facts/concepts. The approach may have several representations: 
a) the creation of pairs of originally independent facts, which occur at the same timepoint 
b) the creation of dependent pairs such as questions and answers (for laboratory test results, questionnaires). 

|concept_id|concept_code|concept_name|concept_class_id|standard_concept|invalid_reason|domain_id|vocabulary_id|
| ----------- | ----------- |-----------| ----------- |----------- |----------- |----------- |----------- |
46234770|76485-2|C reactive protein [Moles/volume] in Serum or Plasma|Lab Test|Standard|Valid|Measurement|LOINC
1620380|LA32146-5|Elevated|Answer|Standard|Valid|Meas Value|LOINC
4115276|254637007|Non-small cell lung cancer|Clinical Finding|Standard|Valid|Condition|SNOMED
35976974|OMOP4997539|EML4-ALK Gene Fusion measurement|DNA Variant|Standard|Valid|Measurement|OMOP Genomic