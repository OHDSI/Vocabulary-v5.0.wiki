## **Vocabulary machinery**

1. In deStandardization/mapping of historical and vaccine administration concepts we faced unexpected results and lots of different patterns of script behavior in SNOMED and ICDs. This is due to a complex (and probably stale) logic of [vocabulary machinery](https://github.com/OHDSI/Vocabulary-v5.0/tree/master/working/packages) that does not cope well with adjustments and requires lots of manual curation. In the long run, the entire machinery has to be revised / refactored. At the moment it may result in inconsistent mapping in a small number of concepts, e.g. missing or excessive mapping to value, duplicative mapping to [pre-coordinated and post-coordinated](https://github.com/OHDSI/Vocabulary-v5.0/wiki/Pre--and-Post-coordination-Modeling) expressions.


## **ICD family vocabulary**

1. Mapping reuse logic among different ICD family vocabularies is corrupted. It leads to occasional different mapping of the same codes among different vocabularies. This will be fixed with an implementation of the CDE (common data environment) for ICD vocabulary family.


## **SNOMED**

1. For a substantial part of SNOMED concepts the validity dates in the concept table do not correspond to them in the sources. The possible reason is generally poor logic of date assignment in the SNOMED load_stage.

2. A [substantial part of concepts](https://github.com/OHDSI/Vocabulary-v5.0/blob/bdae92acd0c3eae7e7d81bcdc42ad290937b9aaf/working/manual_checks_after_generic.sql#L406) with replacement relationships ("Concept replaced by", "Concept same_as to", "Concept alt_to to", "Concept was_a to") do not have valid "Maps to" relationships. A possible reason is a wrong location of the "AddFreshMapsTo" function in the load_stages or conflicting function vs load_stage logic.

3. In the [v20220829_major](https://github.com/OHDSI/Vocabulary-v5.0/releases/tag/v20220829_1661776786) release, we revoked the "Concept poss_eq to" (Inactive possibly equivalent to active) from the list of replacement relationships. It means that "Maps to" relationships will no longer be automatically constructed based on "Concept poss_eq to". This [decision was taken](https://forums.ohdsi.org/t/confused-by-select-from-concept-synonym-where-concept-id-40355052/12863) based on multiple erroneous "Maps to" relationships, previously built from "Concept poss_eq to" (because in many cases one from many was chosen randomly). Also, we allowed 1-to-many linkage for the "Concept poss_eq to" relationship so that multiple relationships that are provided by the source will be included to the concept_relationship table, e.g. "[Integument anomalies: [ichthyosis congenita] or [Darier's] or [keratosis follicularis] or [Meige's] or [Milroy's] or [Mongolian spots] or [pseudoxanthoma elasticum] or [congenital NOS]](https://athena.ohdsi.org/search-terms/terms/40355052)" concept has [7 such links](https://github.com/OHDSI/Vocabulary-v5.0/issues/440). All historical "Maps to" relationships that were build based on "Concept poss_eq to" are preserved for now but will be tagged for removal in a later clean-up job.

4. In deStandardization/mapping of historical and vaccine administration concepts (and probably some other groups) we've missed a small part of them. It mostly happens due to discrepancies in hierarchy (most of the concepts derive from a single ancestor within a group, but a small portion of them are floating in SNOMED without a good hierarchy and should be pulled out manually, which inevitably results in missing concepts).



## **HCPCS/CPT4**


1. Since the vocabulary release [v20230123](https://github.com/OHDSI/Vocabulary-v5.0/releases/tag/v20230123_1674510302.000000) 28 HCPCS codes appear to be reused: 

<table>
  <tr>
   <td>
<strong>concept_id</strong>
   </td>
   <td><strong>HCPCS code</strong>
   </td>
   <td><strong>Old HCPCS name</strong>
   </td>
   <td><strong>New HCPCS name</strong>
   </td>
  </tr>
  <tr>
   <td>44782058
   </td>
   <td>G0030
   </td>
   <td>PET IMAGING PREV PET SINGLE
   </td>
   <td>Patient screened for tobacco use and received tobacco cessation intervention on the date of the encounter or within the previous 12 months (counseling, pharmacotherapy, or both), if identified as a tobacco user
   </td>
  </tr>
  <tr>
   <td>44782059
   </td>
   <td>G0031
   </td>
   <td>PET IMAGING PREV PET MULTPLE
   </td>
   <td>Palliative care services given to patient any time during the measurement period
   </td>
  </tr>
  <tr>
   <td>44782060
   </td>
   <td>G0032
   </td>
   <td>PET FOLLOW SPECT 78464 SINGL
   </td>
   <td>Two or more antipsychotic prescriptions ordered for patients who had a diagnosis of schizophrenia, schizoaffective disorder, or bipolar disorder on or between january 1 of the year prior to the measurement period and the index prescription start date (ipsd) for antipsychotics
   </td>
  </tr>
  <tr>
   <td>44782061
   </td>
   <td>G0033
   </td>
   <td>PET FOLLOW SPECT 78464 MULT
   </td>
   <td>Two or more benzodiazepine prescriptions ordered for patients who had a diagnosis of seizure disorders, rapid eye movement sleep behavior disorder, benzodiazepine withdrawal, ethanol withdrawal, or severe generalized anxiety disorder on or between january 1 of the year prior to the measurement period and the ipsd for benzodiazepines
   </td>
  </tr>
  <tr>
   <td>44782062
   </td>
   <td>G0034
   </td>
   <td>PET FOLLOW SPECT 76865 SINGL
   </td>
   <td>Patients receiving palliative care during the measurement period
   </td>
  </tr>
  <tr>
   <td>44782063
   </td>
   <td>G0035
   </td>
   <td>PET FOLLOW SPECT 78465 MULT
   </td>
   <td>Patient has any emergency department encounter during the performance period with place of service indicator 23
   </td>
  </tr>
  <tr>
   <td>44782064
   </td>
   <td>G0036
   </td>
   <td>PET FOLLOW CORNRY ANGIO SING
   </td>
   <td>Patient or care partner decline assessment
   </td>
  </tr>
  <tr>
   <td>44782065
   </td>
   <td>G0037
   </td>
   <td>PET FOLLOW CORNRY ANGIO MULT
   </td>
   <td>On date of encounter, patient is not able to participate in assessment or screening, including non-verbal patients, delirious, severely aphasic, severely developmentally delayed, severe visual or hearing impairment and for those patients, no knowledgeable informant available
   </td>
  </tr>
  <tr>
   <td>44782066
   </td>
   <td>G0038
   </td>
   <td>PET FOLLOW MYOCARD PERF SING
   </td>
   <td>Clinician determines patient does not require referral
   </td>
  </tr>
  <tr>
   <td>44782067
   </td>
   <td>G0039
   </td>
   <td>PET FOLLOW MYOCARD PERF MULT
   </td>
   <td>Patient not referred, reason not otherwise specified
   </td>
  </tr>
  <tr>
   <td>44782068
   </td>
   <td>G0040
   </td>
   <td>PET FOLLOW STRESS ECHO SINGL
   </td>
   <td>Patient already receiving physical/occupational/speech/recreational therapy during the measurement period
   </td>
  </tr>
  <tr>
   <td>44782069
   </td>
   <td>G0041
   </td>
   <td>PET FOLLOW STRESS ECHO MULT 
   </td>
   <td>Patient and/or care partner decline referral
   </td>
  </tr>
  <tr>
   <td>44782070
   </td>
   <td>G0042
   </td>
   <td>PET FOLLOW VENTRICULOGM SING 
   </td>
   <td>Referral to physical, occupational, speech, or recreational therapy
   </td>
  </tr>
  <tr>
   <td>44782071
   </td>
   <td>G0043
   </td>
   <td>PET FOLLOW VENTRICULOGM MULT
   </td>
   <td>Patients with mechanical prosthetic heart valve
   </td>
  </tr>
  <tr>
   <td>44782072
   </td>
   <td>G0044
   </td>
   <td>PET FOLLOWING REST ECG SINGL
   </td>
   <td>Patients with moderate or severe mitral stenosis
   </td>
  </tr>
  <tr>
   <td>44782073
   </td>
   <td>G0045
   </td>
   <td>PET FOLLOWING REST ECG MULT
   </td>
   <td>Clinical follow-up and mrs score assessed at 90 days following endovascular stroke intervention
   </td>
  </tr>
  <tr>
   <td>44782074
   </td>
   <td>G0046
   </td>
   <td>PET FOLLOW STRESS ECG SINGL
   </td>
   <td>Clinical follow-up and mrs score not assessed at 90 days following endovascular stroke intervention
   </td>
  </tr>
  <tr>
   <td>44782075
   </td>
   <td>G0047
   </td>
   <td>PET FOLLOW STRESS ECG MULT
   </td>
   <td>Pediatric patient with minor blunt head trauma and pecarn prediction criteria are not assessed
   </td>
  </tr>
  <tr>
   <td>40217731
   </td>
   <td>G0050
   </td>
   <td>Residual urine by ultrasound
   </td>
   <td>Patients with a catheter that have limited life expectancy
   </td>
  </tr>
  <tr>
   <td>2617386
   </td>
   <td>G0308
   </td>
   <td>ESRD related svc 4+mo &lt; 2yrs
   </td>
   <td>Creation of subcutaneous pocket with insertion of 180 day implantable interstitial glucose sensor, including system activation and patient training
   </td>
  </tr>
  <tr>
   <td>2617387
   </td>
   <td>G0309
   </td>
   <td>ESRD related svc 2-3mo &lt;2yrs
   </td>
   <td>Removal of implantable interstitial glucose sensor with creation of subcutaneous pocket at different anatomic site and insertion of new 180 day implantable sensor, including system activation
   </td>
  </tr>
  <tr>
   <td>2617388
   </td>
   <td>G0310
   </td>
   <td>ESRD related svc 1 vst &lt;2yrs
   </td>
   <td>Immunization counseling by a physician or other qualified health care professional when the vaccine(s) is not administered on the same date of service, 5 to 15 mins time (this code is used for medicaid billing purposes)
   </td>
  </tr>
  <tr>
   <td>2617389
   </td>
   <td>G0311
   </td>
   <td>ESRD related svs 4+mo 2-11yr
   </td>
   <td>Immunization counseling by a physician or other qualified health care professional when the vaccine(s) is not administered on the same date of service,  16-30 mins time (this code is used for medicaid billing purposes)
   </td>
  </tr>
  <tr>
   <td>2617390
   </td>
   <td>G0312
   </td>
   <td>ESRD relate svs 2-3 mo 2-11y
   </td>
   <td>Immunization counseling by a physician or other qualify  ed health care professional when the vaccine(s) is not administered on the same date of service for ages under 21, 5 to 15 mins time (this code is used for medicaid billing purposes)
   </td>
  </tr>
  <tr>
   <td>2617391
   </td>
   <td>G0313
   </td>
   <td>ESRD related svs 1 mon 2-11y
   </td>
   <td>Immunization counseling by a physician or other qualified health care professional when  the vaccine(s) is not administered on the same date of service for ages under 21, 16-30 mins time (this code is used for medicaid billing purposes)
   </td>
  </tr>
  <tr>
   <td>2617392
   </td>
   <td>G0314
   </td>
   <td>ESRD related svs 4+ mo 12-19
   </td>
   <td>Immunization counseling by a physician or other qualified health care professional for covid-19, ages under 21, 16-30 mins time (this code is used for the medicaid early and periodic screening, diagnostic, and treatment benefit (epsdt)
   </td>
  </tr>
  <tr>
   <td>2617393
   </td>
   <td>G0315
   </td>
   <td>ESRD related svs 2-3mo/12-19
   </td>
   <td>Immunization counseling by a physician or other qualified health care professional for covid-19, ages under 21, 5-15 mins time (this code is used for the medicaid early and periodic screening, diagnostic, and treatment benefit (epsdt)
   </td>
  </tr>
  <tr>
   <td>2617405
   </td>
   <td>G0327
   </td>
   <td>END STAGE RENAL DISEASE (ESRD) RELATED SERVICES LESS THAN FULL MONTH, PER DAY; FOR PATIENTS TWENTY YEARS OF AGE AND OVER
   </td>
   <td>Colorectal cancer screening; blood-based biomarker
   </td>
  </tr>
</table>


Unless the code reuse handling approach is implemented in OMOP, we preserve reused codes with old semantics.

2. The idea about mapping of the concepts associated with death of a patient to the CDM table ‘Death’ is now being discussed in the [Community](https://forums.ohdsi.org/t/death-mapping-to-the-cdm-table/17811) and has not been addressed yet.

3. In 2014 concepts belonging to HCPCS Class (which essentially were[ Berenson-Eggers Type of Service (BETOS)](http://www.cms.gov/Research-Statistics-Data-and-Systems/Statistics-Trends-and-Reports/MedicareFeeforSvcPartsAB/downloads/betosdesccodes.pdf) codes) were dropped from the sources and subsequently deprecated, thus currently HCPCS doesn’t have any internal hierarchy in Athena. The idea is being discussed to use [Restructured BETOS Classification System](https://data.cms.gov/provider-summary-by-type-of-service/provider-service-classifications/restructured-betos-classification-system) for creation of new HCPCS hierarchy.
4. Our aim is to build a unique hierarchy of Procedures with CPT4/HCPCS concepts being embedded into the hierarchy of SNOMED. This work is being made manually and at the moment is only partially completed:

<table>
  <tr>
   <td>
<strong>source_vocabulary_id</strong>
   </td>
   <td><strong>number of concepts in hierarchy</strong>
   </td>
   <td><strong>target_vocabulary_id</strong>
   </td>
  </tr>
  <tr>
   <td>CPT4
   </td>
   <td>9
   </td>
   <td>OMOP Extension
   </td>
  </tr>
  <tr>
   <td>CPT4
   </td>
   <td>631
   </td>
   <td>SNOMED
   </td>
  </tr>
  <tr>
   <td>HCPCS
   </td>
   <td>10
   </td>
   <td>OMOP Extension
   </td>
  </tr>
  <tr>
   <td>HCPCS
   </td>
   <td>1986
   </td>
   <td>SNOMED
   </td>
  </tr>
</table>


5. Currently we have some concerns in building hierarchical relationships between some CPT4/HCPCS concepts which essentially are procedures performed on a cadaver, i.e. organ retrieval operations from cadaver donor, and SNOMED/OMOP Extension. At the moment in SNOMED there is a quite short list of specific concepts for organ-retrieval operations on donor, that’s why some CPT4/HCPCS concepts have become descendants of ordinary organ excision performed without organ-saving technique:

<table>
  <tr>
   <td rowspan="2" >
1389598
   </td>
   <td rowspan="2" >Donor hysterectomy (including cold preservation); open, from cadaver donor
   </td>
   <td rowspan="2" >CPT4
   </td>
   <td>Is a
   </td>
   <td>Abdominal hysterectomy
   </td>
   <td>SNOMED
   </td>
  </tr>
  <tr>
   <td>Is a
   </td>
   <td>Removal of organ from cadaver
   </td>
   <td>SNOMED
   </td>
  </tr>
</table>



Since source concepts are used in health data of a donor, in the course of Data Analysis the question may arise whether the death resulted from the organ excision (e.g. hysterectomy). Unfortunately, at the moment we don’t have a better decision, but we keep watching for new SNOMED/OMOP Extension concepts for  procedures performed on a cadaver.

6. Domains of CPT4 are currently being assigned manually according to the semantics and automatically according to the domains of target Standard concepts that the respective HCPCS concepts are mapped to. This approach leads to imprecise domain assignment. Our aim is to change the logic and assign domains manually to CPT4 Hierarchy Concepts and propagate them down to the descendants and save the domain assignment according to mapping.

7. CPT4/HCPCS concepts that represent Medical Specialties are to be mapped to the respective domain and deStandardized.