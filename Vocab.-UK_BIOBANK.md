# UK Biobank

<hr>
</p>
<p>
OHDSI forums release post: <a href="https://forums.ohdsi.org/t/uk-biobank-vocabulary-release/13014">link</a>.
</p>
<p>
Online showcase of UK Biobank resources: <a href="https://biobank.ctsu.ox.ac.uk/showcase/index.cgi">link</a>.
</p>
<p>
UK Biobank - is a large-scale biomedical database and research resource, containing in-depth genetic and health information from half a million UK participants.
</p>
<h2>Scope of the vocabulary release</h2>


<p>
All concepts were included except the following: Genomics data, Cardiac monitoring (measurement characteristics, such as ECG trace, acceleration, impedance and analysis date), Health related outcomes (except for a few fields coming from the HES dataset), bulk data (Invalid fields, DICOM files, chromosome genotype intensities, CRAM files, etc.).
</p>
<p>
Existing ICD9, ICD10, OPCS4 concepts used as possible answers in the UK Biobank have also been excluded from the UK Biobank vocabulary in order to avoid concept duplication. The concepts of <a href="https://www.hesa.ac.uk/support/documentation/occupational/soc2000">SOC2000</a> vocabulary were also excluded unless it’s recognized as a separate OMOP vocabulary.
</p>
<h2>Concept names</h2>


<p>
All Concepts are assigned the longest of all available names.
</p>
<p>
UK Biobank concepts have one distinct name per concept. However, the extended description of the question, revealing its context, is stored in UK Biobank notes. During the OMOPing the UK Biobank we preserved those descriptions with slight modifications in the concept_synonym table. Modifications imply erasing of non-relevant words and details: ‘Question asked:...’, ‘Participant was asked:...’, ‘ACE touchscreen question:...’, etc.
</p>

<table>
  <tr>
   <td colspan="2" ><strong>Source</strong>
   </td>
   <td colspan="2" ><strong>OMOP</strong>
   </td>
  </tr>
  <tr>
   <td>title
   </td>
   <td>Low calorie drink intake
   </td>
   <td>concept_name
   </td>
   <td>Low calorie drink intake
   </td>
  </tr>
  <tr>
   <td>notes
   </td>
   <td>Question asked: "How many glasses/cans of low calorie or diet drinks (e.g. fizzy, squash) did you drink yesterday?"&lt;p>If the participant activated the Help feature they were shown the message:&lt;p>&lt;i>Low calorie flavoured water should be recorded under low calorie drinks.&lt;/i>
   </td>
   <td>concept_synonym_name
   </td>
   <td>How many glasses/cans of low calorie or diet drinks (e.g. fizzy, squash) did you drink yesterday?
   </td>
  </tr>
</table>


<p>
Concept names for pre-coordinated pairs were built by concatenation according to the following format: <br>‘Question name’: ’Answer name’
</p>
<p>
‘Variable name’: ’Value name’
</p>
<h2>Concept codes</h2>


<p>
In order to provide code uniqueness, for categories ‘c’ was added to category_id and used as concept_code. E.g. “<a href="https://athena.ohdsi.org/search-terms/terms/35809429">c100078” for Biological samples</a>.
</p>
<p>
For Biobank fields (Questions or Variables) field_id was used as concept_code. E.g. “<a href="https://athena.ohdsi.org/search-terms/terms/35814315">30264” for Mean reticulocyte volume acquisition route</a>.
</p>
<p>
For Answers/Values the combination of ‘encoding_id’-’value’ was used as concept_code. E.g. “<a href="https://athena.ohdsi.org/search-terms/terms/35815531">1401-17” for Agoraphobia</a>.
</p>
<h2>Domains</h2>


<p>
Domains for categories were assigned according to CDM specification. For each UK Biobank concept the respective domain was inferred from the concept’s category domain, unit and answer/value type provided by the source.
</p>
<p>
All concepts used as answers to questions are Observations.
</p>
<p>
There are also 4 Meas Values used as possible values for Measurements. The following values are: <a href="https://athena.ohdsi.org/search-terms/terms/35818789">False</a>, <a href="https://athena.ohdsi.org/search-terms/terms/35824579">True</a>, <a href="https://athena.ohdsi.org/search-terms/terms/35820619">Measure invalid</a>, <a href="https://athena.ohdsi.org/search-terms/terms/35820620">Measure not cleanly recoverable from data</a>.
</p>
<h2>Concept_classes</h2>


<p>
<em>Category </em>- all UK Biobank categories were assigned this concept class.<br><em>Question</em> - the concept was assigned this concept class if it represents the question the participant was asked.
</p>
<p>
<em>Variable</em> - the concept was assigned this concept class if it belongs to the Measurement domain or represents technical details of procedure/measurement or it represents the piece of information provided by the provider.
</p>
<p>
<em>Answer</em> - the concept was assigned this concept class if it is related to concept with ‘Question’ concept_class.
</p>
<p>
<em>Value</em> - the concept was assigned this concept class if it is related to concept with ‘Variable’ concept_class.
</p>
<p>
<em>Precoordinated pair</em> - a new concept class for Question/answer or Variable/Value pairs was introduced in order to provide the mappings for combinations. These concepts are Non-standard and always have a mapping to Standard OMOP entities.
</p>
<h2>Standard concepts</h2>


<p>
Standard_concept value was assigned by the following rules:
</p>

<table>
  <tr>
   <td><strong>Concept characteristic</strong>
   </td>
   <td><strong>standard_concept</strong>
   </td>
   <td><strong>Examples</strong>
   </td>
  </tr>
  <tr>
   <td>UK Biobank category
   </td>
   <td>Classification
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/35809418">Alcohol</a>
<p>
<a href="https://athena.ohdsi.org/search-terms/terms/35809427">Baseline characteristics</a>
   </td>
  </tr>
  <tr>
   <td>Non-numeric Question/Variable without mapping
   </td>
   <td>Standard
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/35814797">Added milk to espresso</a>
<p>
<a href="https://athena.ohdsi.org/search-terms/terms/35814924">Cheese spread intake</a>
   </td>
  </tr>
  <tr>
   <td>Non-numeric Question/Variable and Answers/Value with direct mapping provided separately by “Maps to” links
   </td>
   <td>Non-standard
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/35810060">Treatment/medication code</a>
<p>
and
<p>
<a href="https://athena.ohdsi.org/search-terms/terms/35815692">aluzine 20mg tablet</a>
<p>
<a href="https://athena.ohdsi.org/search-terms/terms/35810058">Cancer code, self-reported</a>
<p>
and
<p>
<a href="https://athena.ohdsi.org/search-terms/terms/35826491">mouth cancer</a>
   </td>
  </tr>
  <tr>
   <td>Non-numeric Question/Variable with full mapping equivalent provided through pre-coordinated pairs
   </td>
   <td>Non-standard
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/35811739">HSV-1 seropositivity for Herpes Simplex virus-1</a>
<p>
<a href="https://athena.ohdsi.org/search-terms/terms/35811747">HHV-7 seropositivity for Human Herpesvirus-7</a>
   </td>
  </tr>
  <tr>
   <td>Non-numeric Question/Variable with mapping provided through pre-coordinated pairs
   </td>
   <td>Standard
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/35810540">Noisy workplace</a>
<p>
<a href="https://athena.ohdsi.org/search-terms/terms/35815039">Anaesthethic delivered post delivery</a>
   </td>
  </tr>
  <tr>
   <td>Numeric Question/Variable without mapping and with at least one meaningful predefined Answer/Value
   </td>
   <td>Standard
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/35811136">Lifetime number of depressed periods</a>
<p>
<a href="https://athena.ohdsi.org/search-terms/terms/35810175">Number of days/week walked 10+ minutes</a>
   </td>
  </tr>
  <tr>
   <td>Numeric Question/Variable without at least one meaningful Answer/Value
   </td>
   <td>Non-standard
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/35810552">Number of older siblings</a>
<p>
<a href="https://athena.ohdsi.org/search-terms/terms/35810681">Longest period of unenthusiasm / disinterest</a>
   </td>
  </tr>
  <tr>
   <td>Answer/Value with relevant data underlined
   </td>
   <td>Standard
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/35818789">False</a>
<p>
<a href="https://athena.ohdsi.org/search-terms/terms/35824579">True</a>
   </td>
  </tr>
  <tr>
   <td>Answer/Value without relevant data underlined (flavours of NULL)
   </td>
   <td>Non-standard
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/35820619">Measure invalid</a>
<p>
<a href="https://athena.ohdsi.org/search-terms/terms/35820620">Measure not cleanly recoverable from data</a>
   </td>
  </tr>
</table>


<p>
Pre-coordinated pairs are non-standard concepts but always have mapping to standard ones.
</p>
<h2>Internal and external relationships</h2>



<table>
  <tr>
   <td><strong>From</strong>
   </td>
   <td><strong>Relationship</strong>
   </td>
   <td><strong>To</strong>
   </td>
  </tr>
  <tr>
   <td>UK Biobank category
   </td>
   <td>Category of
   </td>
   <td>UK Biobank field (Question/Variable)
   </td>
  </tr>
  <tr>
   <td>UK Biobank field (Question/Variable)
   </td>
   <td>Has answer
   </td>
   <td>UK Biobank answer
<p>
(Answer/Value)
   </td>
  </tr>
  <tr>
   <td>UK Biobank field (Question/Variable)
   </td>
   <td>Maps to unit
   </td>
   <td>OMOP Standardized units
   </td>
  </tr>
  <tr>
   <td>UK Biobank field (Question/Variable)
   </td>
   <td>Has precoord pair
   </td>
   <td>Precoordinated pair of Question/Answer or Variable/Value
   </td>
  </tr>
  <tr>
   <td>UK Biobank answer
<p>
(Answer/Value)
   </td>
   <td>Has precoord pair
   </td>
   <td>Precoordinated pair of Question/Answer or Variable/Value
   </td>
  </tr>
  <tr>
   <td>Precoordinated pair of Question/Answer or Variable/Value
   </td>
   <td>Maps to
   </td>
   <td>OMOP Standardized concept
   </td>
  </tr>
</table>


<h2>ETL guide</h2>


<ol>

<li>Consider additional letters added to the concept_code and the style used for concatenation of codes.

<li>Depending on the type of mapping delivery (direct “Maps to” links or through pre-coordinated pars), specific JOINs should be used.

<li>Event dates should be extracted from the date/timestamp-type variables associated with variables of interest.

<li>Some variables are mapped to historical concepts based on the context but for some of them it is possible to specify a time period of historical concepts. Use values from such variables (for example, extract value from ‘Age angina diagnosed’ variable) to calculate the exact time period. Also use values from associated variables (for example, for ‘Cancer code, self-reported’ variable, associated variable is ‘Interpolated Year when cancer first diagnosed’) to calculate the exact time period.

<li>“Maps to unit” links should be used for populating the unit_source_value and unit_concept_id fields.
</li>
</ol>
<p>