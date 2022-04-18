<p>
<strong>Logical Observation Identifiers Names and Codes (LOINC)</strong> is a standardized coding system for laboratory and clinical tests, procedures, observations, surveys, and corresponding results.
</p>
<h3><strong>Sources</strong></h3>


<p>
All LOINC source information is obtained from the following:
</p>
<p>
1. <a href="https://loinc.org/downloads/">LOINC Website</a> that is supported by the Regenstrief Institute:
</p>
<ul>

<li>LOINC Table Core (Observations and Measurements)

<li>LOINC Answers

<li>LOINC Multiaxial Hierarchy

<li>LOINC Document Ontology

<li>LOINC Panels and Forms

<li>LOINC Groups

<li>LOINC to SNOMED mapping

<li>LOINC Replacement Mapping
</li>
</ul>
<p>
2. <a href="https://www.nlm.nih.gov/research/umls/mapping_projects/loinc_to_cpt_map.html">The National Library of Medicine (NLM) Website</a>:
</p>
<ul>

<li>LOINC To CPT4 Mapping
</li>
</ul>
<p>
3. <a href="https://loinc.org/file-access/download-id/9031/">LOINC Users' Guide</a>:
</p>
<ul>

<li>Manual table of LOINC Classes
</li>
</ul>
<h3><strong>Concept Names</strong></h3>


<ul>

<li>Values of a “<strong>long_common_name</strong>” field are considered to be preferred terms for concept names.

<li>Values of “<strong>consumer_name</strong>”, “<strong>shortname</strong>” and “<strong>relatednames2</strong>” fields reside in the CONCEPT_SYNONYM table as synonyms.
</li>
</ul>
<h3><strong>Standard Concepts</strong></h3>



<table>
  <tr>
   <td><strong>Source Concept Type</strong>
   </td>
   <td><strong>Standard Concept</strong>
   </td>
  </tr>
  <tr>
   <td>LOINC Observations, Measurements and Procedures
   </td>
   <td>Standard
   </td>
  </tr>
  <tr>
   <td>LOINC Answers
   </td>
   <td>Standard
   </td>
  </tr>
  <tr>
   <td>LOINC Hierarchy
   </td>
   <td>Classification
   </td>
  </tr>
  <tr>
   <td>LOINC Classes
   </td>
   <td>Classification
   </td>
  </tr>
  <tr>
   <td>LOINC Categories
   </td>
   <td>Classification
   </td>
  </tr>
  <tr>
   <td>LOINC Groups
   </td>
   <td>Classification
   </td>
  </tr>
  <tr>
   <td>LOINC Parts (Component, Method, Property, Scale, System, Time)
   </td>
   <td>non-Standard
   </td>
  </tr>
</table>


<h3><strong>Domains and Concept Classes</strong></h3>


<p>
LOINC Concepts are located in such domains as “Observation”, “Measurement”, “Procedure” and “Meas Value”.
</p>
<p>
Previously all concepts with a LOINC property of “<strong>classtype</strong>” with values “<strong>1</strong>” and “<strong>2</strong>” were considered to be Measurements. However, an initial analysis of such extended LOINC properties as “<strong>property</strong>”, <strong>system</strong>”, “<strong>scale_type</strong>”, “<strong>class</strong>”, “<strong>method_typ</strong>”, “<strong>definitiondescription</strong>” and “<strong>survey_quest_text</strong>” revealed that the LOINC domain distribution can be more accurate if used the combinations of LOINC properties. In turn, the Concept Class definition is connected with a defined Domain.
</p>
<p>
So, they were assigned pursuant to the following criteria:
</p>

<table>
  <tr>
   <td><strong>Source</strong>
   </td>
   <td><strong>Dependencies</strong>
   </td>
   <td><strong>Domain</strong>
   </td>
   <td><strong>Concept Class</strong>
   </td>
  </tr>
  <tr>
   <td><strong>Loinc core Table</strong>
   </td>
   <td>A “<strong>classtype</strong>” field value = 1 (Laboratory class) or 2 (Clinical class) AND:
<p>
1. A “<strong>survey_quest_text</strong>” field value contains a question mark, which always defines LOINC questions.
<p>
OR
<p>
2. A “<strong>scale_typ</strong>” field has “<strong>Set</strong>” value indicating concepts used for Clinical Attachments only.
<p>
OR
<p>
3. A “<strong>property</strong>” field value contains:
<p>
• “<strong>Hx</strong>” - History of different clinical and administrative events
<p>
• “<strong>Anat</strong>” - Anatomical sites, points, body structure descriptions
<p>
• “<strong>ClockTime</strong>”, “<strong>Date</strong>”, “<strong>TmStp</strong>”, “<strong>TmStpRange</strong>”, “<strong>DateRange</strong>” - time/date/date and time/ranges of different clinical and administrative events
<p>
• “<strong>Desc</strong>” - Description of procedures or clinical events
<p>
• “<strong>Instrct</strong>” - Instructions
<p>
• “<strong>Loc</strong>” - Location
<p>
• “<strong>Pn</strong>” - Person Name - administrative information about a person
<p>
• “<strong>Addr</strong>” - Address
<p>
• “<strong>EmailAddr</strong>” - Email Address
<p>
• “<strong>Tele</strong>” - Telephone Number
<p>
• “<strong>Xad</strong>” - also Address
<p>
• “<strong>Txt</strong>” - Text - notes and comments
<p>
• “<strong>URI</strong>” - Uniform Resource Identifier
<p>
• “<strong>Bib</strong>” - Bibliographic Citation
<p>
OR
<p>
4. A “<strong>property</strong>” field value is “<strong>ID</strong>” representing Identifiers such as serial numbers, codes and IDS while “system” field value in “<strong>BPU</strong>” (Blood Product Unit - additional information about a blood transfusion), “<strong>^Patient</strong>” (patient related codes), “<strong>Vaccine</strong>” (vaccination-related additional information).
<p>
OR
<p>
5. Values of a “<strong>system</strong>” field are represented by the following:
<p>
• “<strong>^Family member</strong>”,“<strong>Community</strong>”, “<strong>^Brother</strong>”,“<strong>^Daughter</strong>”, “<strong>^Sister</strong>”, “<strong>^Son</strong>” - observational particular person-related data
<p>
• “<strong>^CCD</strong>” - Continuity of Care Document
<p>
• “<strong>^Census tract</strong>” - information about people in a geographic region defined for the purpose of taking a census
<p>
• “<strong>^Clinical trial protocol</strong>” - Clinical trial protocol documentation and reports
<p>
• “<strong>*</strong>” - Mixed category defining sites, types, locations, device peculiarities, etc.
<p>
• “<strong>^Contact</strong>”, “<strong>^Emergency contact</strong>” - contact information
<p>
• “<strong>^Donor</strong>” - a donor type and ID
<p>
• “<strong>^Event</strong>” - information about incidents or events
<p>
• “<strong>^Facility</strong>” - information about services
<p>
• “<strong>Provider</strong>” - provider-related information
<p>
• “<strong>Report</strong>” - report specification
<p>
• “<strong>Repository</strong>” - health data repository
<p>
• “<strong>School</strong>” - a name of a school
<p>
• “<strong>Surgical procedure</strong>” - surgical specification
<p>
OR
<p>
6. values of a “<strong>system</strong>” filed are “<strong>^Patient</strong>” and “<strong>*^Patient</strong>” which contain observational data directly linked with a patient and, simultaneously, values of a “<strong>scale_typ</strong>” field are in:
<p>
• “<strong>Doc</strong>” - various types of documentation
<p>
• “<strong>Nar</strong>” - narrative text
<p>
• “<strong>Nom</strong>” - nominal or categorical responses that do not have a natural ordering
<p>
• “<strong>Ord</strong>” - ordered categorical responses, e.g. “Yes”, “No”.
<p>
while a “<strong>method_typ</strong>” field value is not “<strong>Apgar</strong>” (Apgar score is a screening test used to measure the vital signs of a newborn)
<p>
OR
<p>
7. values of a “<strong>property</strong>” field are in:
<p>
• “<strong>Imp</strong>” - impression/interpretation of a study - is used to represent a property when the evaluation is a mental abstraction based on one a collection of measurements and/or data.
<p>
• “<strong>Find</strong>” - findings (seem to be Observations in all cases regardless of the “system”, but not)
<p>
• “<strong>NRat</strong>” - number = count/time - e.g. “How many cigars are you smoking per week now?”
<p>
• “<strong>Num</strong>” - number - e.g. “[#] Pregnancies”
<p>
• “<strong>PrThr</strong>” - the presence of symptoms, historical facts, statuses, etc.
<p>
• “<strong>RelRto</strong>” - relative ratio - e.g. relative risk of developing a disease
<p>
• “<strong>Time</strong>” - time aspects - age, hours, years, etc.
<p>
• “<strong>Type</strong>” - a mixed category with a general notion of something
<p>
• “<strong>Arb</strong>” - arbitrary - a mixed category, e.g. “Informed consent obtained” or “RhoGam candidate”
<p>
while values of a “<strong>class</strong>” field are not “<strong>COAG</strong>” (it includes laboratory, tests related to hemostasis) and “<strong>PULM</strong>” (it is about measurements of respiratory function).
<p>
A general exclusion criterion: a “<strong>long_common_name</strong>” field value contains the words as “<strong>scale</strong>” or “<strong>score</strong>” (they indicate “Measurement” domain).
   </td>
   <td>Observation
   </td>
   <td>Clinical Observation
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>OR
<p>
8. class = ‘<strong>RAD</strong>’ - radiology - represents radiology procedures like CT, XR, MR and so on
<p>
Exclusion: a “partnumber” field = LP7753-9 (Qn) or LP200093-5 (Calcium score) or LP200395-4 (Densitometry)
   </td>
   <td>Procedure
   </td>
   <td>Clinical Observation
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>Other cases when a “classtype” field value = 1 (Laboratory class)
   </td>
   <td>Measurement
   </td>
   <td>Lab Test
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>Other cases when a “classtype” field value = 2 (Clinical class)
   </td>
   <td>Measurement
   </td>
   <td>Clinical Observation
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>A “classtype” field value = 3 (Claims attachment)
   </td>
   <td>Observation
   </td>
   <td>Claims Attachment
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>A “classtype” field value = 4 (Surveys)
   </td>
   <td>Observation
   </td>
   <td>Survey
   </td>
  </tr>
  <tr>
   <td>LOINC Hierarchy
   </td>
   <td>A “<strong>Code</strong> text” field value contains the following:
<p>
• “identifier”, “ID”, “number”, “name”, “age”, “status”, “provider”, “subject”, “device”, “version”, “ICD code”, “coding system”, “priority”
<p>
• “time”, “date”, “date and time”, “term”
<p>
• “comment”, “narrative”, “note”, “directive”, “attachment”, “reference”, “interpretation”, “summary”, “information”, “suggestion”, “administration”, “route”, “instruction”, “intention”, “consent”, “report”, “flowsheet”,
<p>
• “recommended”, “reported”, “received”, “requested”, “reviewed”, “ordered”, “available”, “issued”, “performed”,
<p>
• “lifetime risk”, “risk factor” “alert”, “known exposure”, “not yet categorized”, “reason for”
<p>
At the same time a “<strong>code_text</strong>” field value does not contain: “thrombin time”, “clotting time”, “bleeding time”, “clot formation”, “kaolin activated time”, “closure time”, “protein feed time”, “Recalcification time”, “reptilase time” ,”russell viper venom time”, “implanted device”,” dosage.vial”, “isolate”, “within lymph node”, “cancer specimen”, “tumor”, “chromosome”, “inversion”, “bioavailable”.
   </td>
   <td>Observation
   </td>
   <td>LOINC Hierarchy
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>A “path_to_root” field includes LP29684-5 (Radiology)
   </td>
   <td>Procedure
   </td>
   <td>LOINC Hierarchy
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>Other values of a “code_text” field
   </td>
   <td>Measurement
   </td>
   <td>LOINC Hierarchy
   </td>
  </tr>
  <tr>
   <td>LOINC Classes
   </td>
   <td>LOINC Class <strong>name</strong> contains such the words as “history”, “report”, “document”, “miscellaneous”, “public health”
   </td>
   <td>Observation
   </td>
   <td>LOINC Class
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>Other cases
   </td>
   <td>Measurement
   </td>
   <td>LOINC Class
   </td>
  </tr>
  <tr>
   <td>LOINC Group
   </td>
   <td>A “parentgroupid” field = LG85-3 (Radiology) or LG41849-7 (Region imaged: Lower extremity) or LG41814-1 (LG41814-1)
   </td>
   <td>Procedure
   </td>
   <td>LOINC Group
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>Other cases
   </td>
   <td>Measurement
   </td>
   <td>LOINC Group
   </td>
  </tr>
  <tr>
   <td>LOINC Answer
   </td>
   <td>Independently
   </td>
   <td>Meas Value
   </td>
   <td>Answer
   </td>
  </tr>
</table>


<h3><strong>Relationships</strong></h3>


<p>
Relationships are defined within LOINC and between LOINC and CPT, and LOINC and SNOMED:
</p>
<h4><strong>I. Internal LOINC relationships</strong></h4>


<p>
A purpose of Internal LOINC relationships is to build a LOINC Hierarchy, which makes it easier to sort and browse the database.
</p>

<table>
  <tr>
   <td><strong>Relationship (reverse relationship)</strong>
   </td>
   <td><strong>From</strong>
   </td>
   <td><strong>To</strong>
   </td>
  </tr>
  <tr>
   <td>Maps to
<p>
(Mapped from)
   </td>
   <td>Each LOINC concept
   </td>
   <td>The same LOINC concept
   </td>
  </tr>
  <tr>
   <td>Is a
<p>
(Subsumes)
   </td>
   <td>Descendant LOINC Class
   </td>
   <td>Ancestor LOINC Class
   </td>
  </tr>
  <tr>
   <td>Is a
<p>
(Subsumes)
   </td>
   <td>LOINC Group
   </td>
   <td>LOINC Group Category
   </td>
  </tr>
  <tr>
   <td>Is a
<p>
(Subsumes)
   </td>
   <td>LOINC Measurement or Observation
   </td>
   <td>LOINC Class
   </td>
  </tr>
  <tr>
   <td>Is a
<p>
(Subsumes)
   </td>
   <td>LOINC Measurement or Observation
   </td>
   <td>LOINC Group
   </td>
  </tr>
  <tr>
   <td>Is a
<p>
(Subsumes)
   </td>
   <td>Descendant LOINC Measurement or Observation
   </td>
   <td>Ancestor LOINC Measurement or Observation
   </td>
  </tr>
  <tr>
   <td>Panel contains
<p>
(Contained in panel)
   </td>
   <td>LOINC Panel
   </td>
   <td>LOINC Measurement or Observation
   </td>
  </tr>
  <tr>
   <td>Has Answer
<p>
(Answer of)
   </td>
   <td>LOINC Question
   </td>
   <td>LOINC Answer
   </td>
  </tr>
  <tr>
   <td>Has type of service
<p>
(Type of service of)
   </td>
   <td>LOINC Measurement or Observation
   </td>
   <td>LOINC concept indicating a Type of Service (Document Ontology)
   </td>
  </tr>
  <tr>
   <td>Has subject matter
<p>
(Subject matter of)
   </td>
   <td>LOINC Measurement or Observation
   </td>
   <td>LOINC concept indicating a Subject Matter Domain (Document Ontology)
   </td>
  </tr>
  <tr>
   <td>Has role
<p>
(Role of)
   </td>
   <td>LOINC Measurement or Observation
   </td>
   <td>LOINC concept indicating a Role (Document Ontology)
   </td>
  </tr>
  <tr>
   <td>Has setting
<p>
(Setting of)
   </td>
   <td>LOINC Measurement or Observation
   </td>
   <td>LOINC concept indicating a Setting (Document Ontology)
   </td>
  </tr>
  <tr>
   <td>Has kind
<p>
(Kind of)
   </td>
   <td>LOINC Measurement or Observation
   </td>
   <td>LOINC concept indicating a Kind of Document (Document Ontology)
   </td>
  </tr>
  <tr>
   <td>Concept replaced by
<p>
(Concept replaces)
   </td>
   <td>Upgraded LOINC concept
   </td>
   <td>New LOINC concept
   </td>
  </tr>
  <tr>
   <td>Has component<br><br>(Component of)
   </td>
   <td>LOINC Measurement or Observation
   </td>
   <td>LOINC Component
   </td>
  </tr>
  <tr>
   <td>Has method<br><br>(Method of)
   </td>
   <td>LOINC Measurement or Observation
   </td>
   <td>LOINC Method
   </td>
  </tr>
  <tr>
   <td>Has property<br><br>(Property of)
   </td>
   <td>LOINC Measurement or Observation
   </td>
   <td>LOINC Property
   </td>
  </tr>
  <tr>
   <td>Has scale type<br><br>(Scale type of)
   </td>
   <td>LOINC Measurement or Observation
   </td>
   <td>LOINC Scale
   </td>
  </tr>
  <tr>
   <td>Has system<br><br>(System of)
   </td>
   <td>LOINC Measurement or Observation
   </td>
   <td>LOINC System
   </td>
  </tr>
  <tr>
   <td>Has time aspect<br><br>(Time aspect of)
   </td>
   <td>LOINC Measurement or Observation
   </td>
   <td>LOINC Time
   </td>
  </tr>
</table>


<h4><strong>II. External LOINC relationships</strong></h4>


<p>
The purpose of External LOINC relationships is the following: to simplify a cross-analysis of clinical information systems, laboratory information, specifications or standards with a context of combined use of the LOINC and such a coding system as either the SNOMED or CPT4, or PPI.
</p>

<table>
  <tr>
   <td><strong>Relationship</strong>
   </td>
   <td><strong>From</strong>
   </td>
   <td><strong>To</strong>
   </td>
   <td><strong>Description</strong>
   </td>
   <td><strong>Count</strong>
   </td>
  </tr>
  <tr>
   <td>LOINC - SNOMED eq
   </td>
   <td>LOINC Lab Test
   </td>
   <td>SNOMED concept of 705114005 “LOINC Code System” (Qualifier Value)
   </td>
   <td>An identifier for a LOINC referenced component according to <a href="https://confluence.ihtsdotools.org/download/attachments/38260209/doc_LoincWithSnomed_Current-en-US_INT_20170403.pdf?api=v2">the "Using LOINC with SNOMED CT" guide</a>. Note, this is not a mapping!
   </td>
   <td>22560
   </td>
  </tr>
  <tr>
   <td>LOINC - SNOMED eq
   </td>
   <td>LOINC Hierarchy
   </td>
   <td>SNOMED Body Structure (the “Spec Anatomic Site” domain)
   </td>
   <td>Defines a body structure observed or measured
   </td>
   <td>26
   </td>
  </tr>
  <tr>
   <td>LOINC - SNOMED eq
   </td>
   <td>LOINC Hierarchy
   </td>
   <td>SNOMED Morph Abnormality (the “Observation” domain)
   </td>
   <td>Indicates present in certain disease states structures which observed or measured
   </td>
   <td>3
   </td>
  </tr>
  <tr>
   <td>LOINC - SNOMED eq
   </td>
   <td>LOINC Hierarchy
   </td>
   <td>SNOMED Observable Entity (the “Observation” domain)
   </td>
   <td>Represents an entity observed or measured
   </td>
   <td>8
   </td>
  </tr>
  <tr>
   <td>LOINC - SNOMED eq
   </td>
   <td>LOINC Hierarchy
   </td>
   <td>SNOMED Organism (the “Observation” domain)
   </td>
   <td>Defines a microorganism measured
   </td>
   <td>116
   </td>
  </tr>
  <tr>
   <td>LOINC - SNOMED eq
   </td>
   <td>LOINC Hierarchy
   </td>
   <td>SNOMED Substance (domains of “Device” and “Observation”)
   </td>
   <td>Represents a biological substance or pharmacological agent measured
   </td>
   <td>849
   </td>
  </tr>
  <tr>
   <td>LOINC - SNOMED eq
   </td>
   <td>LOINC Hierarchy
   </td>
   <td>SNOMED Specimen (the “Specimen” domain)
   </td>
   <td>Indicates a specimen source observed or measured
   </td>
   <td>4
   </td>
  </tr>
  <tr>
   <td>LOINC - CPT4 eq
   </td>
   <td>LOINC Lab Test
   </td>
   <td>CPT4 Procedure or Measurement
   </td>
   <td>Defines link from a LOINC concept to a less granular CPT4 concept
   </td>
   <td>1886
   </td>
  </tr>
  <tr>
   <td>Mapped from
   </td>
   <td>LOINC Survey/Clinical Observation/Answer
   </td>
   <td>PPI Observation or Measurement
   </td>
   <td>Indicates an equivalent mapping from a concept of the PPI questionnaire-like vocabulary to a corresponding LOINC concept
   </td>
   <td>2155
   </td>
  </tr>
</table>


<h4><strong>III. Hierarchy</strong></h4>


<p>
All internal “Is a” and “Panel contains” relationships participate in the creation of the CONCEPT_ANCESTOR table, creating an internal hierarchy within the LOINC. 
</p>
<p>
<strong>IIIa. OMOP CDM  hierarchical  crosswalk  between  LOINC  and  SNOMED</strong> was built by the following sequence of actions: 
</p>
<p>
1.  Assemblage of the pool of attributes for Standard fully-defined SNOMED Expressions of the Measurement Domain.
</p>
<p>
2.  Connection  of  SNOMED  Attributes  to  LOINC  Laboratory  Procedures using LOINC Parts and modified LOINC/SNOMED CT Collaborative Files.
</p>
<p>
3. Multi-axial matching of sharable attributes in different combinations for Standard LOINC and SNOMED Measurements (see Figure 1).
</p>
<p>
<img src="images/1.jpg" width="70%" alt="alt_text" title="image_tooltip">
</p>
<p>
Figure 1. The methodology of an automated hierarchical crosswalk between LOINC Laboratory tests and SNOMED CT Measurements.
</p>
<p>
The SQL script for the crosswalk creation is available in the OHDSI GitHub Repository as the part of the LOINC load stage (<a href="https://github.com/OHDSI/Vocabulary-v5.0/blob/55bc0bc13e7df2e7335a4e127d59c2563b1fc0d1/LOINC/load_stage.sql#L938">steps 17-22</a>). As a result, there are 16,5K hierarchical links between LOINC Laboratory Tests and SNOMED Measurements.They are represented by “Is a” relationships (with reverse of “Subsumes”) which semantically embed LOINC Laboratory tests, as a descendant, “under” SNOMED Measurements in the OMOP Hierarchy of Measurements (see tables 1 and 2).
</p>
<table>
  <tr>
   <td><strong>loinc_code</strong>
   </td>
   <td><strong>loinc_name</strong>
   </td>
   <td><strong>relationship_id</strong>
   </td>
   <td><strong>snomed_code</strong>
   </td>
   <td><strong>snomed _name</strong>
   </td>
  </tr>
  <tr>
   <td>69941-3
   </td>
   <td>Glucose [Moles/volume] in Serum or Plasma --20 minutes post dose lactose PO
   </td>
   <td>Is a
   </td>
   <td>33747003
   </td>
   <td>Glucose measurement, blood
   </td>
  </tr>
  <tr>
   <td>69942-1
   </td>
   <td>Glucose [Moles/volume] in Serum or Plasma --40 minutes post dose lactose PO
   </td>
   <td>Is a
   </td>
   <td>33747003
   </td>
   <td>Glucose measurement, blood
   </td>
  </tr>
  <tr>
   <td>69943-9
   </td>
   <td>Glucose [Moles/volume] in Serum or Plasma --20 minutes post 50 g lactose PO
   </td>
   <td>Is a
   </td>
   <td>33747003
   </td>
   <td>Glucose measurement, blood
   </td>
  </tr>
  <tr>
   <td>69944-7
   </td>
   <td>Glucose [Moles/volume] in Serum or Plasma --40 minutes post 50 g lactose PO
   </td>
   <td>Is a
   </td>
   <td>33747003
   </td>
   <td>Glucose measurement, blood
   </td>
  </tr>
  <tr>
   <td>70208-4
   </td>
   <td>Glucose [Moles/volume] in Serum or Plasma --pre 100 g glucose PO
   </td>
   <td>Is a
   </td>
   <td>33747003
   </td>
   <td>Glucose measurement, blood
   </td>
  </tr>
  <tr>
   <td>72895-6
   </td>
   <td>Glucose [Moles/volume] in Serum or Plasma --2.5 hours post dose lactose PO
   </td>
   <td>Is a
   </td>
   <td>33747003
   </td>
   <td>Glucose measurement, blood
   </td>
  </tr>
  <tr>
   <td>72896-4
   </td>
   <td>Glucose [Moles/volume] in Serum or Plasma --15 minutes post dose lactose PO
   </td>
   <td>Is a
   </td>
   <td>33747003
   </td>
   <td>Glucose measurement, blood
   </td>
  </tr>
  <tr>
   <td>74084-5
   </td>
   <td>Glucose [Moles/volume] in Serum or Plasma --15 minutes post 50 g lactose PO
   </td>
   <td>Is a
   </td>
   <td>33747003
   </td>
   <td>Glucose measurement, blood
   </td>
  </tr>
  <tr>
   <td>74774-1
   </td>
   <td>Glucose [Mass/volume] in Serum, Plasma or Blood
   </td>
   <td>Is a
   </td>
   <td>33747003
   </td>
   <td>Glucose measurement, blood
   </td>
  </tr>
  <tr>
   <td>75405-1
   </td>
   <td>Glucose [Moles/volume] in Serum or Plasma --1.5 hours post dose triple bolus
   </td>
   <td>Is a
   </td>
   <td>33747003
   </td>
   <td>Glucose measurement, blood
   </td>
  </tr>
  <tr>
   <td>75637-9
   </td>
   <td>Glucose [Moles/volume] in Serum or Plasma --45 minutes post 50 g lactose PO
   </td>
   <td>Is a
   </td>
   <td>33747003
   </td>
   <td>Glucose measurement, blood
   </td>
  </tr>
  <tr>
   <td>77677-3
   </td>
   <td>Glucose [Moles/volume] in Serum, Plasma or Blood --2 hours post meal
   </td>
   <td>Is a
   </td>
   <td>33747003
   </td>
   <td>Glucose measurement, blood
   </td>
  </tr>
  <tr>
   <td>77681-5
   </td>
   <td>Glucose [Moles/volume] in Serum or Plasma --11 hour post XXX challenge
   </td>
   <td>Is a
   </td>
   <td>33747003
   </td>
   <td>Glucose measurement, blood
   </td>
  </tr>
  <tr>
   <td>77135-2
   </td>
   <td>Glucose [Moles/volume] in Serum, Plasma or Blood
   </td>
   <td>Is a
   </td>
   <td>33747003
   </td>
   <td>Glucose measurement, blood
   </td>
  </tr>
  <tr>
   <td>93791-2
   </td>
   <td>Glucose [Mass/volume] mean in Serum or Plasma
   </td>
   <td>Is a
   </td>
   <td>33747003
   </td>
   <td>Glucose measurement, blood
   </td>
  </tr>
</table>

Table 1. The extract from the hierarchical crosswalk for more granular LOINC Laboratory tests, which are connected to a generic SNOMED Measurement through the “Is a” relationship. 


</p>
<table>
  <tr>
   <td><strong>snomed_code</strong>
   </td>
   <td><strong>snomed _name</strong>
   </td>
   <td><strong>relationship_id</strong>
   </td>
   <td><strong>loinc_code</strong>
   </td>
   <td><strong>loinc_name</strong>
   </td>
  </tr>
  <tr>
   <td>33747003
   </td>
   <td>Glucose measurement, blood
   </td>
   <td>Subsumes
   </td>
   <td>93791-2
   </td>
   <td>Glucose [Mass/volume] mean in Serum or Plasma
   </td>
  </tr>
  <tr>
   <td>33747003
   </td>
   <td>Glucose measurement, blood
   </td>
   <td>Subsumes
   </td>
   <td>96799-2
   </td>
   <td>Glucose [Mass/volume] in Serum or Plasma --30 minutes post dose arginine
   </td>
  </tr>
  <tr>
   <td>33747003
   </td>
   <td>Glucose measurement, blood
   </td>
   <td>Subsumes
   </td>
   <td>96800-8
   </td>
   <td>Glucose [Mass/volume] in Serum or Plasma --1 hour post dose arginine
   </td>
  </tr>
  <tr>
   <td>33747003
   </td>
   <td>Glucose measurement, blood
   </td>
   <td>Subsumes
   </td>
   <td>96802-4
   </td>
   <td>Glucose [Mass/volume] in Serum or Plasma --1.5 hours post dose arginine
   </td>
  </tr>
  <tr>
   <td>33747003
   </td>
   <td>Glucose measurement, blood
   </td>
   <td>Subsumes
   </td>
   <td>6762-9
   </td>
   <td>Glucose [Mass/volume] in Serum or Plasma --1.5 hours post 50 g lactose PO
   </td>
  </tr>
  <tr>
   <td>33747003
   </td>
   <td>Glucose measurement, blood
   </td>
   <td>Subsumes
   </td>
   <td>2339-0
   </td>
   <td>Glucose [Mass/volume] in Blood
   </td>
  </tr>
  <tr>
   <td>33747003
   </td>
   <td>Glucose measurement, blood
   </td>
   <td>Subsumes
   </td>
   <td>13865-1
   </td>
   <td>Glucose [Mass/volume] in Serum or Plasma --2.5 hours post 50 g lactose PO
   </td>
  </tr>
  <tr>
   <td>33747003
   </td>
   <td>Glucose measurement, blood
   </td>
   <td>Subsumes
   </td>
   <td>6756-1
   </td>
   <td>Glucose [Mass/volume] in Serum or Plasma --4.5 hours post 75 g glucose PO
   </td>
  </tr>
  <tr>
   <td>33747003
   </td>
   <td>Glucose measurement, blood
   </td>
   <td>Subsumes
   </td>
   <td>12610-2
   </td>
   <td>Glucose [Mass/volume] in Serum or Plasma --2 hours post XXX challenge
   </td>
  </tr>
  <tr>
   <td>33747003
   </td>
   <td>Glucose measurement, blood
   </td>
   <td>Subsumes
   </td>
   <td>27432-4
   </td>
   <td>Glucose [Mass/volume] in Serum or Plasma --8th specimen post XXX challenge
   </td>
  </tr>
  <tr>
   <td>33747003
   </td>
   <td>Glucose measurement, blood
   </td>
   <td>Subsumes
   </td>
   <td>1539-6
   </td>
   <td>Glucose [Mass/volume] in Serum or Plasma --4 hours post 75 g glucose PO
   </td>
  </tr>
  <tr>
   <td>33747003
   </td>
   <td>Glucose measurement, blood
   </td>
   <td>Subsumes
   </td>
   <td>25669-3
   </td>
   <td>Glucose [Moles/volume] in Serum or Plasma --3.5 hours post dose glucose
   </td>
  </tr>
  <tr>
   <td>33747003
   </td>
   <td>Glucose measurement, blood
   </td>
   <td>Subsumes
   </td>
   <td>32359-2
   </td>
   <td>Glucose [Moles/volume] in Serum or Plasma --10 minutes post dose glucose
   </td>
  </tr>
  <tr>
   <td>33747003
   </td>
   <td>Glucose measurement, blood
   </td>
   <td>Subsumes
   </td>
   <td>14743-9
   </td>
   <td>Glucose [Moles/volume] in Capillary blood by Glucometer
   </td>
  </tr>
  <tr>
   <td>33747003
   </td>
   <td>Glucose measurement, blood
   </td>
   <td>Subsumes
   </td>
   <td>1548-7
   </td>
   <td>Glucose [Mass/volume] in Serum or Plasma --pre 0.5 g/kg glucose IV
   </td>
  </tr>
</table>

Table 2. The extract from the hierarchical crosswalk for the generic SNOMED Measurement, which is connected to more granular LOINC Laboratory tests through a “Subsumes” relationship.

</p>
<p>
<strong>Future plans</strong>
</p>
<p>
As far SNOMED and LOINC put on hold the collaborative work, the hierarchy can be extended through the creation of hierarchical mappings for those LOINC Parts and SNOMED Attributes which do not exist yet, which can be incorporated into existing SQL-script. However, this approach looks time-consuming. Thus, we plan to review the status of Classification concepts of LOINC Hierarchy, which, becoming standard and being integrated into the LOINC-SNOMED Hierarchy as descendants of generic SNOMED concepts, can bring along all related Standard Measurements.
</p>