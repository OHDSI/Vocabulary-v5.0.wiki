## **Vocabulary machinery**

1. In deStandardization/mapping of historical and vaccine administration concepts we faced unexpected results and lots of different patterns of script behavior in SNOMED and ICDs. This is due to a complex (and probably stale) logic of [vocabulary machinery](https://github.com/OHDSI/Vocabulary-v5.0/tree/master/working/packages) that does not cope well with adjustments and requires lots of manual curation. In the long run, the entire machinery has to be revised / refactored. At the moment it may result in inconsistent mapping in a small number of concepts, e.g. missing or excessive mapping to value, duplicative mapping to [pre-coordinated and post-coordinated](https://github.com/OHDSI/Vocabulary-v5.0/wiki/Pre--and-Post-coordination-Modeling) expressions.


## **ICD family vocabulary**

1. Mapping reuse logic among different ICD family vocabularies is corrupted. It leads to occasional different mapping of the same codes among different vocabularies. This will be fixed with an implementation of the CDE (common data environment) for the ICD vocabulary family.


## **SNOMED**

1. In the [v20220829_major](https://github.com/OHDSI/Vocabulary-v5.0/releases/tag/v20220829_1661776786) release, we revoked the "Concept poss_eq to" (Inactive possibly equivalent to active) from the list of replacement relationships. It means that "Maps to" relationships will no longer be automatically constructed based on "Concept poss_eq to". This [decision was taken](https://forums.ohdsi.org/t/confused-by-select-from-concept-synonym-where-concept-id-40355052/12863) based on multiple erroneous "Maps to" relationships, previously built from "Concept poss_eq to" (because in many cases one from many was chosen randomly). Also, we allowed 1-to-many linkage for the "Concept poss_eq to" relationship so that multiple relationships that are provided by the source will be included in the concept_relationship table, e.g. "[Integument anomalies: [ichthyosis congenita] or [Darier's] or [keratosis follicularis] or [Meige's] or [Milroy's] or [Mongolian spots] or [pseudoxanthoma elasticum] or [congenital NOS]](https://athena.ohdsi.org/search-terms/terms/40355052)" concept has [7 such links](https://github.com/OHDSI/Vocabulary-v5.0/issues/440). All historical "Maps to" relationships that were build based on "Concept poss_eq to" are preserved for now but will be tagged for removal in a later clean-up job.

2. We've missed a small part of the deStandardization/mapping of historical and vaccine administration concepts (and probably some other groups). It mostly happens due to discrepancies in the hierarchy (most of the concepts derive from a single ancestor within a group, but a small portion of them are floating in SNOMED without a good hierarchy and should be pulled out manually, which inevitably results in missing concepts).



## **HCPCS**



1. Since the vocabulary release [v20240229](https://github.com/OHDSI/Vocabulary-v5.0/releases/tag/v20240229_1709217174.000000) 40 HCPCS codes appear to be reused: 
<details>
<summary>The list of the reused concepts</summary>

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
   <td><strong>Reused code effective date</strong>
   </td>
  </tr>
  <tr>
   <td>40664450
   </td>
   <td>CS
   </td>
   <td>Item or service related, in whole or in part, to an illness, injury, or condition that was caused by or exacerbated by the effects, direct or indirect, of the 2010 oil spill in the gulf of mexico, including but not limited to subsequent clean-up activi...
   </td>
   <td>Cost-sharing waived for specified covid-19 testing-related services that result in and order for or administration of a covid-19 test and/or used for cost-sharing waived preventive services furnished via telehealth in rural health clinics and federally qualified health centers during the covid-19 public health emergency
   </td>
   <td>2020-03-01
   </td>
  </tr>
   <td>40217479
   </td>
   <td>A4560
   </td>
   <td>Pessary
   </td>
   <td>Neuromuscular electrical stimulator (nmes), disposable, replacement only
   </td>
   <td>2023-04-01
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
   <td>2023-01-01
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
   <td>2022-01-01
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
   <td>2022-01-01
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
   <td>2022-01-01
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
   <td>2022-01-01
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
   <td>2022-01-01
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
   <td>2022-01-01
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
   <td>2022-01-01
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
   <td>2022-01-01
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
   <td>2022-01-01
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
   <td>2022-01-01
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
   <td>2022-01-01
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
   <td>2022-01-01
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
   <td>2022-01-01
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
   <td>2022-01-01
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
   <td>2022-01-01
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
   <td>2022-01-01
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
   <td>2022-01-01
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
   <td>2022-01-01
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
   <td>2023-01-01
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
   <td>2023-01-01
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
   <td>2022-05-11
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
   <td>2022-05-11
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
   <td>2022-05-11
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
   <td>2022-05-11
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
   <td>2022-05-11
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
   <td>2022-05-11
  <tr>
   </td>
   <td>2617394
   </td>
   <td>G0316
   </td>
   <td>ESRD related svs 1vis/12-19y
   </td>
   <td>Prolonged hospital inpatient or observation care evaluation and management service(s) beyond the total time for the primary service (when the primary service has been selected using time on the date of the primary service); each additional 15 minutes by the physician or qualified healthcare professional, with or without direct patient contact (list separately in addition to cpt codes 99223, 99233, and 99236 for hospital inpatient or observation care evaluation and management services). (do not report g0316 on the same date of service as other prolonged services for evaluation and management 99358, 99359, 99418, 99415, 99416). (do not report g0316 for any time unit less than 15 minutes)
   </td>
   <td>2023-01-01
   </td>
  </tr>
  <tr>
   <td>2617395
   </td>
   <td>G0317
   </td>
   <td>END STAGE RENAL DISEASE (ESRD) RELATED SERVICES DURING THE COURSE OF TREATMENT, FOR PATIENTS 20 YEARS OF AGE AND OVER; WITH 4 OR MORE FACE-TO-FACE PHYSICIAN VISITS PER MONTH
   </td>
   <td>Prolonged nursing facility evaluation and management service(s) beyond the total time for the primary service (when the primary service has been selected using time on the date of the primary service); each additional 15 minutes by the physician or qualified healthcare professional, with or without direct patient contact (list separately in addition to cpt codes 99306, 99310 for nursing facility evaluation and management services). (do not report g0317 on the same date of service as other prolonged services for evaluation and management 99358, 99359, 99418). (do not report g0317 for any time unit less than 15 minutes)
   </td>
   <td>2023-01-01
   </td>
  </tr>
  <tr>
   <td>2617396
   </td>
   <td>G0318
   </td>
   <td>END STAGE RENAL DISEASE (ESRD) RELATED SERVICES DURING THE COURSE OF TREATMENT, FOR PATIENTS 20 YEARS OF AGE AND OVER; WITH 2 OR 3 FACE-TO-FACE PHYSICIAN VISITS PER MONTH
   </td>
   <td>Prolonged home or residence evaluation and management service(s) beyond the total time for the primary service (when the primary service has been selected using time on the date of the primary service); each additional 15 minutes by the physician or qualified healthcare professional, with or without direct patient contact (list separately in addition to cpt codes 99345, 99350 for home or residence evaluation and management services). (do not report g0318 on the same date of service as other prolonged services for evaluation and management 99358, 99359, 99417). (do not report g0318 for any time unit less than 15 minutes)
   </td>
   <td>2023-01-01
   </td>
  </tr>
  <tr>
   <td>2617398
   </td>
   <td>G0320
   </td>
   <td>END STAGE RENAL DISEASE (ESRD) RELATED SERVICES FOR HOME DIALYSIS PATIENTS PER FULL MONTH; FOR PATIENTS UNDER TWO YEARS OF AGE TO INCLUDE MONITORING FOR ADEQUACY OF NUTRITION, ASSESSMENT OF GROWTH AND DEVELOPMENT, AND COUNSELING OF PARENTS
   </td>
   <td>Home health services furnished using synchronous telemedicine rendered via a real-time two-way audio and video telecommunications system
   </td>
   <td>2023-01-01
   </td>
  </tr>
  <tr>
   <td>2617399
   </td>
   <td>G0321
   </td>
   <td>END STAGE RENAL DISEASE (ESRD) RELATED SERVICES FOR HOME DIALYSIS PATIENTS PER FULL MONTH; FOR PATIENTS TWO TO ELEVEN YEARS OF AGE TO INCLUDE MONITORING FOR ADEQUACY OF NUTRITION, ASSESSMENT OF GROWTH AND DEVELOPMENT, AND COUNSELING OF PARENTS
   </td>
   <td>Home health services furnished using synchronous telemedicine rendered via telephone or other real-time interactive audio-only telecommunications system
   </td>
   <td>2023-01-01
   </td>
  </tr>
  <tr>
   <td>2617400
   </td>
   <td>G0322
   </td>
   <td>END STAGE RENAL DISEASE (ESRD) RELATED SERVICES FOR HOME DIALYSIS PATIENTS PER FULL MONTH; FOR PATIENTS TWELVE TO NINETEEN YEARS OF AGE TO INCLUDE MONITORING FOR ADEQUACY OF NUTRITION, ASSESSMENT OF GROWTH AND DEVELOPMENT, AND COUNSELING OF PARENTS
   </td>
   <td>The collection of physiologic data digitally stored and/or transmitted by the patient to the home health agency (i.e., remote patient monitoring)
   </td>
   <td>2023-01-01
   </td>
  </tr>
  <tr>
   <td>2617401
   </td>
   <td>G0323
   </td>
   <td>END STAGE RENAL DISEASE (ESRD) RELATED SERVICES FOR HOME DIALYSIS PATIENTS PER FULL MONTH; FOR PATIENTS TWENTY YEARS OF AGE AND OLDER
   </td>
   <td>Care management services for behavioral health conditions, at least 20 minutes of clinical psychologist or clinical social worker time, per calendar month. (these services include the following required elements: initial assessment or follow-up monitoring, including the use of applicable validated rating scales; behavioral health care planning in relation to behavioral/psychiatric health problems, including revision for patients who are not progressing or whose status changes; facilitating and coordinating treatment such as psychotherapy, coordination with and/or referral to physicians and practitioners who are authorized by medicare to prescribe medications and furnish e/m services, counseling and/or psychiatric consultation; and continuity of care with a designated member of the care team)
   </td>
   <td>2023-01-01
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
   <td>2021-07-01
   </td>
  </tr>
  <tr>
   <td>2718911
   </td>
   <td>J9350
   </td>
   <td>Injection, topotecan, 4 mg (Deprecated)
   </td>
   <td>Injection, mosunetuzumab-axgb, 1 mg
   </td>
   <td>2023-07-01
   </td>
  </tr>
  <tr>
   <td>2718383
   </td>
   <td>J1440
   </td>
   <td>Injection, filgrastim (g-csf), 300 mcg (Deprecated)
   </td>
   <td>Fecal microbiota, live - jslm, 1 ml
   </td>
   <td>2023-07-01
   </td>
  </tr>
  <tr>
   <td>2718917
   </td>
   <td>J9380
   </td>
   <td>Vincristine sulfate, 5 mg (Deprecated)
   </td>
   <td>Injection, teclistamab-cqyv, 0.5 mg
   </td>
   <td>2023-07-01
   </td>
  </tr>
 <tr>
   <td>44786452
   </td>
   <td>G9247
   </td>
   <td>Patient had at least one medical visit in each 6 month period of the 24 month measurement period, with a minimum of 60 days between medical visits (Deprecated)
   </td>
   <td>Patient had two eligible encounters at least 90 days apart or one eligible encounter and one hiv viral load test at least 90 days apart
   </td>
   <td>2025-01-01
   </td>
  </tr>
<tr>
   <td>40217329
   </td>
   <td>G2077
   </td>
   <td>Periodic assessment; assessing periodically by qualified personnel to determine the most appropriate combination of services and treatment (provision of the services by a medicare-enrolled opioid treatment program); list separately in (Deprecated)
   </td>
   <td>Periodic assessment; assessing periodically by an otp practitioner and includes a review of moud dosing, treatment response, other substance use disorder treatment needs, responses and patient-identified goals, and other relevant physical and psychiatric treatment needs and goals; assessment may be informed by administration of a standardized, evidence-based social determinants of health risk assessment to identify unmet health-related social needs, or the need and interest for harm reduction interventions and recovery support services (provision of the services by a medicare-enrolled opioid treatment program); list separately in addition to each primary code
   </td>
   <td>2025-01-01
   </td>
  </tr>
<tr>
   <td>44786451
   </td>
   <td>G9246
   </td>
   <td>Patient did not have at least one medical visit in each 6 month period of the 24 month measurement period, with a minimum of 60 days between medical visits (Deprecated)
   </td>
   <td>Patient did not have two eligible encounters at least 90 days apart or one eligible encounter and one hiv viral load test at least 90 days apart
   </td>
   <td>2025-01-01
   </td>
  </tr>
<tr>
   <td>40217330
   </td>
   <td>G2076
   </td>
   <td>Intake activities, including initial medical examination that is a complete, fully documented physical evaluation and initial assessment by a program physician or a primary care physician, or an authorized healthcare professional under the (Deprecated)
   </td>
   <td>Intake activities, including initial medical examination that is conducted by an appropriately licensed practitioner and preparation of a care plan, which may be informed by administration of a standardized, evidence-based social determinants of health risk assessment to identify unmet health-related social needs, and that includes the patient's goals and mutually agreed-upon actions for the patient to meet those goals, including harm reduction interventions; the patient's needs and goals in the areas of education, vocational training, and employment; and the medical and psychiatric, psychosocial, economic, legal, housing, and other recovery support services that a patient needs and wishes to pursue, conducted by an appropriately licensed/credentialed personnel (provision of the services by a medicare-enrolled opioid treatment program); list separately in addition to each primary code
   </td>
   <td>2025-01-01
   </td>
  </tr>
<tr>
   <td>1552693
   </td>
   <td>M1259
   </td>
   <td>Patients listed on the kidney-pancreas transplant waitlist or who received a living donor transplant within the first year following initiation of dialysis (Deprecated)
   </td>
   <td>Patient status documented within the first year of initiating dialysis
   </td>
   <td>2025-01-01
   </td>
  </tr>
<tr>
   <td>1552694
   </td>
   <td>M1260
   </td>
   <td>Patients who were not listed on the kidney-pancreas transplant waitlist or patients who did not receive a living donor transplant within the first year following initiation of dialysis (Deprecated)
   </td>
   <td>Patient status not documented within the first year of initiating dialysis
   </td>
   <td>2025-01-01
   </td>
  </tr>
</table>
</details>
Unless the code reuse handling approach is implemented in OMOP, we preserve reused codes with old semantics.

HCPCS code ‘J9321, Injection, pemetrexed (sandoz) not therapeutically equivalent to j9305, 10 mg’ was added on 2023-07-01 and subsequently deleted as a duplicate of code J9297. On 2024-01-01 this concept code was reused and assigned with another description: ‘‘J9321, Injection, epcoritamab-bysp, 0.16 mg’. As the previous concept code was initially added by mistake as duplicative and deleted by the source in the scope of the same source version, we assumed that it was not widely presented in the raw data and that new brand-specific concept code would be more actively used. In this case, we do not preserve the old code description as an exception to our general logic.


2. In 2014 concepts belonging to HCPCS Class (which essentially were[ Berenson-Eggers Type of Service (BETOS)](http://www.cms.gov/Research-Statistics-Data-and-Systems/Statistics-Trends-and-Reports/MedicareFeeforSvcPartsAB/downloads/betosdesccodes.pdf) codes) were dropped from the sources and subsequently deprecated, thus currently HCPCS doesn’t have any internal hierarchy in Athena. The idea is being discussed to use [Restructured BETOS Classification System](https://data.cms.gov/provider-summary-by-type-of-service/provider-service-classifications/restructured-betos-classification-system) for the creation of a new HCPCS hierarchy.
3. Our aim is to build a unique hierarchy of Procedures with HCPCS concepts being embedded into the hierarchy of SNOMED/OMOP Extension. This work is being made manually and at the moment is only partially completed:

<table>
  <tr>
   <td>
<strong>source_vocabulary_id</strong>
   </td>
   <td><strong>number of concepts without hierarchical relationships to SNOMED/OMOP Ext</strong>
   </td>
   <td><strong>number of concepts in hierarchy</strong>
   </td>
   <td><strong>target_vocabulary_id</strong>
   </td>
  </tr>
  <tr>
   <td rowspan="2" >HCPCS
   </td>
   <td rowspan="2" >9366
   </td>
   <td rowspan="2" >1426
   </td>
   <td rowspan="2" >OMOP Extension/SNOMED
   </td>
  </tr>
  <tr>
  </tr>
</table>


*This number does not include Modifiers and Classification concepts



4. HCPCS concepts that represent Medical Specialties are to be mapped to the respective domain and deStandardized.
5. The problem of CPT4/HCPCS Modifiers reorganization is under [discussion](https://forums.ohdsi.org/t/cpt4-and-hcpcs-procedure-modifiers/5160/11). 


## CPT4



1. Our aim is to build a unique hierarchy of Procedures with CPT4 concepts being embedded into the hierarchy of SNOMED/OMOP Extension. This work is being made manually and at the moment is only partially completed:

<table>
  <tr>
   <td>
<strong>source_vocabulary_id</strong>
   </td>
   <td><strong>number of concepts without hierarchical relationships to SNOMED/OMOP Ext*</strong>
   </td>
   <td><strong>number of concepts in hierarchy</strong>
   </td>
   <td><strong>target_vocabulary_id</strong>
   </td>
  </tr>
  <tr>
   <td rowspan="2" >CPT4
   </td>
   <td rowspan="2" >7048
   </td>
   <td rowspan="2" >5577
   </td>
   <td rowspan="2" >OMOP Extension/SNOMED
   </td>
  </tr>
  <tr>
  </tr>
</table>


*This number does not include Modifiers and Classification concepts 



2. Currently we have some concerns in building hierarchical relationships between some CPT4 concepts which essentially are procedures performed on a cadaver, i.e. organ retrieval operations from a cadaver donor, and SNOMED/OMOP Extension. At the moment there is a quite short list of specific concepts for organ-retrieval operations on donors in SNOMED, that’s why some CPT4 concepts have become descendants of ordinary organ excision performed without organ-saving technique:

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
   <td>4021529
   </td>
   <td>Abdominal hysterectomy
   </td>
   <td>SNOMED
   </td>
  </tr>
  <tr>
   <td>Is a
   </td>
   <td>606749
   </td>
   <td>Removal of organ from cadaver
   </td>
   <td>SNOMED
   </td>
  </tr>
</table>



Since source concepts are used in the health data of a donor, in the course of Data Analysis the question may arise whether the death resulted from the organ excision (e.g. hysterectomy). The idea of hierarchy creation for procedures performed on a cadaver is being discussed to allow distinguishing such concepts in the course of Data Analysis.



3. Domains of CPT4 are currently assigned according to [specific patterns](https://github.com/OHDSI/Vocabulary-v5.0/blob/92c0e60f5290ce6877f32abc66bb96fa77ed3559/CPT4/load_stage.sql#L439), defined with help of regexp expressions, and according to the domains of target Standard concepts that the respective CPT4 concepts are mapped to. This approach leads to imprecise domain assignment. Our aim is to change the logic and assign domains manually to CPT4 Hierarchy Concepts and propagate them down to the descendants and save the domain assignment according to mapping.
4. CPT4 concepts that represent Medical Specialties are to be mapped to the respective domain and deStandardized.
5. The problem of CPT4/HCPCS Modifiers reorganization is under [discussion](https://forums.ohdsi.org/t/cpt4-and-hcpcs-procedure-modifiers/5160/11). 
6. The CPT Editorial Panel approves new Vaccine and Immunization codes and releases them to the AMA website quarterly or sometimes even monthly. These changes often are not captured by our releases of CPT4 OMOP vocabulary, as we take UMLS as a source, and it’s updated bi-annually. Besides, the newly introduced stable cadence of bi-annual OHDSI Vocabulary releases limits our ability to add codes on requests. It may pose a problem for CDM users, who need these codes for their research.
The Vocabulary Team usually includes such concepts in the nearest scheduled CPT4 release (see Roadmap) on request. We recommend adding the necessary codes to the local CDMs in case of urgent need.

7. In CPT4 deprecated by the source concepts are excluded from the internal CPT4 hierarchy. They appear to be ‘orphans’ with no hierarchical relationships or mapping. They should be assigned proper links to SNOMED/OMOP ext/etc.


## VANDF


1. Nearly 30% of VANDF mappings, related to solutions of all kinds (topical solution, injectable solution, etc.) are incorrect. These mappings are coming directly from the source data. VANDF and target RxNorm concepts differ in the amount of ingredients and concentration of the ingredients. We have found no differences in ingredients between VANDF and RxNorm concepts. Therefore, mappings may be used for the drug_exposure population, unless drug dosages are a prime question of the study. The examples of the mappings are represented below:

<table>
  <tr>
   <td>
<strong>VANDF concept_code</strong>
   </td>
   <td><strong>VANDF concept_name</strong>
   </td>
   <td><strong>Relationship_id</strong>
   </td>
   <td><strong>RxNorm concept_code</strong>
   </td>
   </td>
   <td><strong>RxNorm concept_name</strong>
   </td>
  </tr>
  <tr>
   <td>4003882
   </td>
   <td>CEPHAPIRIN NA 20GM/VIL INJ
   </td>
   <td>Maps to
   </td>
   <td>313899
   </td>
   </td>
   <td>cephapirin 417 MG/ML Injectable Solution
   </td>
  </tr>
  <tr>
   <td>4004136
   </td>
   <td>GENTAMICIN SO4 10MG/ML (PF) INJ
   </td>
   <td>Maps to
   </td>
   <td>1870676
   </td>
   </td>
   <td>2 ML gentamicin 10 MG/ML Injection
   </td>
  </tr>
  <tr>
   <td>4004199
   </td>
   <td>MEPIVACAINE HCL 3% INJ
   </td>
   <td>Maps to
   </td>
   <td>1305263
   </td>
   </td>
   <td>1.7 ML mepivacaine hydrochloride 30 MG/ML Cartridge
   </td>
  </tr>
  <tr>
   <td>4004573
   </td>
   <td>MEZLOCILLIN NA 1GM/VIL INJ
   </td>
   <td>Maps to
   </td>
   <td>311689
   </td>
   </td>
   <td>mezlocillin 250 MG/ML Injectable Solution
   </td>
  </tr>
  <tr>
   <td>4004574
   </td>
   <td>MEZLOCILLIN NA 2GM/VIL INJ
   </td>
   <td>Maps to
   </td>
   <td>311689
   </td>
   </td>
   <td>mezlocillin 250 MG/ML Injectable Solution
   </td>
  </tr>
  <tr>
   <td>4005823
   </td>
   <td>DOPAMINE HCL 80MG/ML INJ
   </td>
   <td>Maps to
   </td>
   <td>1743953
   </td>
   </td>
   <td>5 ML dopamine hydrochloride 80 MG/ML Injection
   </td>
  </tr>
  <tr>
   <td>4006008
   </td>
   <td>MANNITOL 100MG/ML INJ
   </td>
   <td>Maps to
   </td>
   <td>1791395
   </td>
   </td>
   <td>500 ML mannitol 100 MG/ML Injection
   </td>
  </tr>
  <tr>
   <td>4007046
   </td>
   <td>RANITIDINE HCL 150MG GRANULES,EFFERVSC
   </td>
   <td>Maps to
   </td>
   <td>827179
   </td>
   </td>
   <td>ranitidine 1 MG/ML Oral Solution
   </td>
  </tr>
</table>

## **CMS Place of Service**



1. Since the vocabulary release [v20240830](https://github.com/OHDSI/Vocabulary-v5.0/releases/tag/v20240830_1725004358.000000) one CMS Place of Service code appears to be reused: 

<table>
  <tr>
   <td>
<strong>concept_id</strong>
   </td>
   <td><strong>concept_code</strong>
   </td>
   <td><strong>Old concept name</strong>
   </td>
   <td><strong>New concept name</strong>
   </td>
   <td><strong>Reused code effective date</strong>
   </td>
  </tr>
  <tr>
   <td>8970
   </td>
   <td>27
   </td>
   <td>Inpatient Long-term Care
   </td>
   <td>Outreach Site/ Street
   </td>
   <td>2023-10-01
   </td>
  </tr>
</table>

Unless the code reuse handling approach is implemented in OMOP, we preserve reused codes with old semantics.