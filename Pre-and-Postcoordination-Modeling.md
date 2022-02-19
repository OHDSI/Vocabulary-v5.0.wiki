# Introduction
The variety of available data standards/sources exhibits the entities' semantics in different manners. The most common types of semantics reflexion utilized by ontologies are _Precoordination_  and _Postcoordination_.

# Precoordination  
The approach allows coding the complex multiaxial terms as 1 and the only explicit concept. Naturally not all the events that occurred in the real world may be reflected this way. 

# Postcordiantion
The approach allows coding the complex terms as a combination of several facts/concepts. The approach may have several representations: 
* a) the creation of pairs of originally independent facts, which occur at the same timepoint 
* b) the creation of dependent pairs such as questions and answers (for laboratory test results, questionnaires). 

# OMOP CDM prospectives 
Both modeling methods are widely used in OMOP CDM and permit the end-user to define the phenotypes of interest in the most relevant ways.
The precoordiantion is a prerogative of vocabularies enrichment, while the postcoordination is a modality available due to CDM Structure and ETL rules application.
Classical CDM tables allowing the dependent facts to be stored in are Measurement and Observation. 
Tha systemic(CDM based) ways to postcoordinate are: [FACT_RELATIONSHIP](https://ohdsi.github.io/CommonDataModel/cdm54.html#FACT_RELATIONSHIP) table population,modifier_of_event_id ([measurement_event_id](https://ohdsi.github.io/CommonDataModel/cdm54.html#:~:text=measurement_event_id) and [observation_event_id](https://ohdsi.github.io/CommonDataModel/cdm54.html#:~:text=observation_event_id)) with mandatory population of mofifier_of_field_concept_id ( [meas_event_field_concept_id](https://ohdsi.github.io/CommonDataModel/cdm54.html#:~:text=meas_event_field_concept_id) , [obs_event_field_concept_id](https://ohdsi.github.io/CommonDataModel/cdm54.html#:~:text=obs_event_field_concept_id)).

# Examples of Modeling approach
Most frequent issues may be stored in different ways described in table below:

|example|concept_id|concept_code|concept_name|concept_class_id|standard_concept|invalid_reason|domain_id|vocabulary_id|modeling type|entity type|depedency type
| -----------| ----------- | ----------- |-----------| ----------- |----------- |----------- |----------- |----------- |----------- |----------- |----------- |
Laboratory Finding|46234770|76485-2|C reactive protein [Moles/volume] in Serum or Plasma|Lab Test|Standard|Valid|Measurement|LOINC|postcoordination|fact#1|Q
Laboratory Finding|1620380|LA32146-5|Elevated|Answer|Standard|Valid|Meas Value|LOINC|postcoordination|fact#1.1|A
Laboratory Finding|37108742|119971000119104|Elevated C-reactive protein|Clinical Finding|Standard|Valid|Condition|SNOMED|precoordination
|||||||||||||
Histroical Context|4214956|417662000|History of clinical finding in subject|Context-dependent|Standard|Valid|Observation|SNOMED|postcoordination|fact#1|Q
Histroical Context|4329847|22298006|Myocardial infarction|Clinical Finding|Standard|Valid|Condition|SNOMED|postcoordination|fact#1.1|A
Histroical Context|4163874|399211009|History of myocardial infarction|Context-dependent|Standard|Valid|Observation|SNOMED|precoordination
|||||||||||||
Complex Facts|35615125|16026431000119101|Chronic venous thrombosis|Clinical Finding|Standard|Valid|Condition|SNOMED|postcoordination|fact#1|
Complex Facts|35615062|15972501000119101|Thrombosis of right iliac artery|Clinical Finding|Standard|Valid|Condition|SNOMED|postcoordination|fact#2|
Complex Facts|35616025|293451000119102|Chronic deep vein thrombosis of right iliac vein|Clinical Finding|Standard|Valid|Condition|SNOMED|precoordination


