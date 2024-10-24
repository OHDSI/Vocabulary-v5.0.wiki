<h2><strong>Read</strong></h2>


<p>
Read is a clinical terminology system used by the UK National Health Service (NHS) to record patient information in healthcare IT systems. Read used to be a standard terminology in the UK until NHS switched to SNOMED CT. 
</p>
<p>
Read Codes cover a wide range of patient care topics, including clinical signs and symptoms, laboratory tests and results, diagnoses, procedures, occupation, social circumstances, ethnicity, and religion.
</p>
<h2>Sources</h2>


<p>
All Read information is obtained from the following sources:
</p>
<ul>

<li>Information Services Division (ISD) supported by the National Health Service (NHS) <a href="https://isd.digital.nhs.uk/trud/user/guest/group/0/pack/1/subpack/21/releases">Website</a></li>

<li><a href="https://isd.digital.nhs.uk/trud/user/guest/group/0/pack/9/subpack/9/releases">NHS Data migration portal: mappings from Read to SNOMED</a></li>
</ul>
<h2>Transformation</h2>


<p>
The procedures for transforming Concepts from the source to the OMOP Standard Vocabularies can be found on the <a href="https://github.com/OHDSI/Vocabulary-v5.0/tree/master/Read">OHDSI GitHub</a>.
</p>
<h2>Concept names</h2>


<p>
Concept names are assigned based on the length of the descriptions. If the description_long field is filled in the source, it is used as the name. If that field is not populated but the description field is, then the term in the description field becomes the concept name. If neither of the first two fields has a name, we use the description_short field.
</p>
<h2>Concept codes</h2>


<p>
Concept codes are a concatenation of two source fields: readcode and termcode.
</p>
<h2>Domains</h2>


<p>
Domains are assigned based on the domain of the target standard concept. If the mapping changes to a concept with a different domain or the target concept changes its domain, the previous domain is combined with the new one, for example, "Condition/Procedure."
</p>
<h2>Concept_classes</h2>


<p>
All Read concepts are in the “Read” concept_class_id.
</p>
<h2>Standard concepts</h2>


<p>
All concepts are Non-Standard.
</p>
<h2>Concept_relationships</h2>


<p>
There are no internal relationships between Read codes. The only available relationships are mappings to the standard codes (eg. ‘Maps to’, ‘Maps to value’)
</p>