#### Authors: Anton Tatur, Oleg Zhuk, Anna Ostropolets, Vlad Korsik, Polina Talapova, Alexander Davydov, Christian Reich.


# ATC overview
 \
In OHDSI Standardized Vocabularies, the Anatomical Therapeutic Chemical (ATC) Classification System is used as the basis of the Drug hierarchy. The vocabulary itself is maintained by the World Health Organization Collaborating Centre for Drug Statistics Methodology (WHOCC) and is built around the organ or system the drugs target and their therapeutic, pharmacological, and chemical characteristics. ATC codes function as semantic identifiers. RxNorm and RxNorm Extensions are hierarchical descendants of the ATC concepts.


## ATC use cases

ATC can be used in two situations: (i) as a categorization of drugs instead of a concept set and (ii) as source codes. The latter is because ATC 5th class codes are mostly ingredients (but not all!), and ATC is the most established international drug vocabular, many data assets use it for defining prescription or administered drugs.

### Using ATC for ETL

All ATC concepts are either "Classification" (Valid concepts) or "Non-standard" (Invalid concepts). You can use “Maps to” links to get RxNorm ingredients if you have ATC codes in your source. Some of the ATC 5th level codes have multiple ingredients. Levels beyond ATC 5th do not have links to ingredients. 


### Using ATC for retrieving drugs within a group

An example can be retrieving all drugs that belong to glucocorticosteroids and have systemic route (oral or injectable but not topical). . To do that you’d first specify a list of ATC codes:


<table>
  <tr>
   <td>concept_id
   </td>
   <td>concept_code
   </td>
   <td>concept_class
   </td>
   <td>concept_name
   </td>
  </tr>
  <tr>
   <td>21602723
   </td>
   <td>H02A
   </td>
   <td>ATC 3rd
   </td>
   <td>CORTICOSTEROIDS FOR SYSTEMIC USE, PLAIN
   </td>
  </tr>
  <tr>
   <td>21602745
   </td>
   <td>H02B
   </td>
   <td>ATC 3rd
   </td>
   <td>CORTICOSTEROIDS FOR SYSTEMIC USE, COMBINATIONS
   </td>
  </tr>
</table>


In the hierarchy, ATC codes are positioned above the RxNorm and RxNorm Extensions codes. They are considered ancestors, while RxNorm / RxNorm Extensions are descendants. 

You’d then select all descendants of these two codes in Atlas or query concept_ancestor where 2 ATC codes are ancestor_concept_id. Note that the resulting set will also contain ingredients, which you will need to exclude if you are looking for drugs with systemic route only (ingredient does not have the route specified).

**Use case 2:** to get all ingredients for an ATC code

ATC class 5 codes are directly mapped to Ingredients. , there are four types of relationships between ATC codes and ingredients: ATC - RxNorm pr lat, ATC - RxNorm sec lat, ATC - RxNorm pr up, and ATC - RxNorm sec up (explained below).


<table>
  <tr>
   <td>concept_id
   </td>
   <td>concept_code
   </td>
   <td>concept_class
   </td>
   <td>concept_name
   </td>
  </tr>
  <tr>
   <td>21600104
   </td>
   <td>A02BD03 
   </td>
   <td>ATC 5th
   </td>
   <td>lansoprazole, amoxicillin and metronidazole; systemic
   </td>
  </tr>
</table>



# ATC structure


### Concept Code and Concept Name

ATC codes are alphanumeric and vary by classification level:



* **1st Class:** One letter (e.g., **A**).
* **2nd Class:** One letter + two digits (e.g., **A01**).
* **3rd Class:** One letter + three digits (e.g., **A01A**).
* **4th Class:** Two letters + three digits (e.g., **A01AA**).
* **5th Class:** Full code for specific ingredients (e.g., **A01AA01** for 	Sodium fluoride).

Each level adds more specificity to the drug's classification.

The concept names follow this format:



* **1st-3rd Classes:** Uppercase.
* **4th Class:** Initcap.
* **5th Class:** Lowercase, includes active ingredient(s) or group(s) and route of administration, separated by a semicolon “;”. Multiple routes for one product are separated by commas.

    **Example:**


<table>
  <tr>
   <td>
concept_id
   </td>
   <td>concept_code
   </td>
   <td>class
   </td>
   <td>concept_name
   </td>
  </tr>
  <tr>
   <td>21605007
   </td>
   <td>R
   </td>
   <td>ATC 1st
   </td>
   <td>RESPIRATORY SYSTEM
   </td>
  </tr>
  <tr>
   <td>21603248
   </td>
   <td>R03
   </td>
   <td>ATC 2nd
   </td>
   <td>DRUGS FOR OBSTRUCTIVE AIRWAY DISEASES
   </td>
  </tr>
  <tr>
   <td>21603327
   </td>
   <td>R03D
   </td>
   <td>ATC 3rd
   </td>
   <td>OTHER SYSTEMIC DRUGS FOR OBSTRUCTIVE AIRWAY DISEASES
   </td>
  </tr>
  <tr>
   <td>21603328
   </td>
   <td>R03DA
   </td>
   <td>ATC 4th
   </td>
   <td>Xanthines
   </td>
  </tr>
  <tr>
   <td>21603333
   </td>
   <td>R03DA05
   </td>
   <td>ATC 5th
   </td>
   <td>aminophylline; systemic, rectal
   </td>
  </tr>
</table>


* Some 5th Classes ('combinations' or 'various' classes), include their 4th-level class name first. 
Original name: A01AA30 - combinations
OMOPized name: A01AA30 - caries prophylactic agents - combinations; local oral
* Deprecated or updated codes are marked with “[D]” or “[U]”.


### OMOP Conversion of ATC Administration Routes

[Routes in ATC](https://atcddd.fhi.no/atc_ddd_index/#:~:text=Route%20of%20administration%20(Adm.R)) are converted into OMOPized routes, with key changes:



* "O" (oral) is split into “oral” (enteral) and “local oral” (e.g., dental products).
* Combination of oral and parenteral routes is classified as "systemic".
* Different inhalation forms are combined into a single “inhalation” form.


## Concept Status (Standardness)

Valid ATC codes are classified as "Classification", while invalid ATC codes are considered "Non-standard".


## Domains

All ATC concepts belong to the "Drug" domain.


## Concept Relationships

Relationships exist within ATC and with a lot of other vocabularies. Only relationships between ATC and RxNorm (Maps to, ATC - RxNorm, ATC - RxNorm primary lateral/secondary lateral/primary uphill/secondary uphill)) are actively curated, while others are legacy. For more details see Main ATC-specific relationships.


## Source codes

Codes are obtained from the current [WHOCC ATC/DDD Index](https://www.whocc.no/atc_ddd_index), processed and then handled according to the instructions that can be found in the [ATC github folder](https://github.com/OHDSI/Vocabulary-v5.0/tree/master/ATC). DDD alterations and ATC code changes are automatically processed through our [ATC web scraper](https://github.com/OHDSI/Vocabulary-v5.0/blob/master/working/packages/vocabulary_download/py_load_atc.sql). Codes that are discontinued without a replacement are labeled as "D" (deprecated), while those with a replacement code are labeled as "U" (upgraded).


# Transformation from source vocabulary into the OHDSI Standardized Vocabularies

The code for ATC integration into the OMOP Standard Vocabularies can be found [on the OHDSI GitHub](https://github.com/OHDSI/Vocabulary-v5.0/tree/master/ATC). In the August 2024 release, we changed the ATC - RxNorm link algorithm. Previous knowledge engineering included deconstruction of the ATC concepts to attributes (ingredient and route of administration), matched them with the RxNorm attributes, such as Dose form and Ingredient. More information can be found [here](https://pubmed.ncbi.nlm.nih.gov/38269764/). In August 2024, we started building ATC - RxNorm relationships based on external sources through a data-driven approach.


## Step 1. Data collection

We developed advanced [SQL scripts](https://github.com/OHDSI/Vocabulary-v5.0/tree/master/ATC) to efficiently gather and integrate data from various authoritative sources.The list of used external data sources:


<table>
  <tr>
   <td>Source
   </td>
   <td>Description
   </td>
  </tr>
  <tr>
   <td>UMLS (<a href="https://www.nlm.nih.gov/research/umls/">link</a>, <a href="https://github.com/OHDSI/Vocabulary-v5.0/tree/master/UMLS">link</a>)
   </td>
   <td><strong>UMLS (Unified Medical Language System)</strong>:
<p>
A comprehensive set of biomedical terms and concepts maintained by the U.S. National Library of Medicine, designed to integrate multiple health and biomedical vocabularies and standards.
   </td>
  </tr>
  <tr>
   <td>DMD (<a href="https://www.nhsbsa.nhs.uk/pharmacies-gp-practices-and-appliance-contractors/dictionary-medicines-and-devices-dmd">link</a>, <a href="https://github.com/OHDSI/Vocabulary-v5.0/tree/master/dmd">link</a>)
   </td>
   <td><strong>DMD (Dictionary of Medicines and Devices - UK)</strong>:
<p>
A standardized database of medicines and medical devices used in the UK, providing consistent information for electronic prescribing and healthcare systems.
   </td>
  </tr>
  <tr>
   <td>GRR (<a href="https://www.iqvia.com/">link</a>, <a href="https://github.com/OHDSI/Vocabulary-v5.0/tree/master/GRR">link</a>)
   </td>
   <td><strong>GRR (Global Reference Repository - IQVIA)</strong>:
<p>
A global drug database developed by IQVIA, providing standardized, structured information on pharmaceutical products for regulatory and commercial use worldwide.
   </td>
  </tr>
  <tr>
   <td>VANDF (<a href="https://www.pbm.va.gov/nationalformulary.asp">link</a>, <a href="https://github.com/OHDSI/Vocabulary-v5.0/tree/master/VANDF">link</a>)
   </td>
   <td><strong>VANDF (Veterans Affairs National Drug File)</strong>:
<p>
A drug terminology system used by the U.S. Department of Veterans Affairs for managing medication information, including drug names, classes, and interactions.
   </td>
  </tr>
  <tr>
   <td>BDPM (<a href="https://base-donnees-publique.medicaments.gouv.fr/">link</a>, <a href="https://github.com/OHDSI/Vocabulary-v5.0/tree/master/BDPM">link</a>)
   </td>
   <td><strong>BDPM (Base de Données Publique des Médicaments - France)</strong>:
<p>
The public drug database of France, providing official information about medicines authorized for use in the country, including indications, dosages, and safety information.
   </td>
  </tr>
  <tr>
   <td>Z-Index (<a href="https://www.z-index.nl/english">link</a>)
   </td>
   <td>Z-Index maintains and updates the G-Standaard, the Dutch drug database which is used by all parties in healthcare in the Netherlands. The G-Standaard contains all the products that are dispensed by or used in the pharmacy. Proprietary data.
   </td>
  </tr>
  <tr>
   <td>Norway drug bank (<a href="https://www.legemiddelsok.no/">link</a>)
   </td>
   <td><strong>Norway Drug Bank (Legemiddelverket)</strong>:
<p>
A national database maintained by the Norwegian Medicines Agency, containing detailed information about approved medicines in Norway.
   </td>
  </tr>
  <tr>
   <td>JMDC (<a href="https://www.jmdc.co.jp/en/">link</a>, <a href="https://github.com/OHDSI/Vocabulary-v5.0/tree/master/JMDC">link</a>)
   </td>
   <td><strong>JMDC (Japan Medical Data Center)</strong>:
<p>
A medical data provider in Japan offering a wide range of healthcare-related data, including drug databases used for research, analysis, and insurance claims.
   </td>
  </tr>
  <tr>
   <td>KDC (<a href="https://www.mfds.go.kr/eng/">link</a>)
   </td>
   <td><strong>KDC (Korean Drug Code)</strong>:
<p>
A drug coding system managed by the Ministry of Food and Drug Safety (MFDS) in Korea, providing standardized information on pharmaceutical products in Korea.
   </td>
  </tr>
</table>



## Step 2. Data harmonization

External sources provide relationships between ATC concepts and Drugs at different levels. In some cases, they classify [Branded Drugs](https://athena.ohdsi.org/search-terms/terms?conceptClass=Branded+Drug&vocabulary=RxNorm&page=1&pageSize=15&query=) (concepts with ingredient, brand, dose form, and drug strength), in others - [Clinical Drugs](https://athena.ohdsi.org/search-terms/terms?conceptClass=Clinical+Drug&vocabulary=RxNorm&page=1&pageSize=15&query=) (concepts with ingredient, dose form, and drug strength), [Clinical Drug Forms](https://athena.ohdsi.org/search-terms/terms?conceptClass=Clinical+Drug+Form&vocabulary=RxNorm&page=1&pageSize=15&query=) (Ingredient and dose form), or even simple [Ingredients](https://athena.ohdsi.org/search-terms/terms?conceptClass=Ingredient&vocabulary=RxNorm&page=1&pageSize=15&query=). 

To ensure maximum coverage, we used only mappings at the level of Clinical Drug Form or below from these sources. After extracting the relationships to RxNorm concepts at these levels, we leveraged the concept_ancestor table to roll up mappings from classes below Clinical Drug Forms back to Clinical Drug Forms.

For example, if the source provides the mapping for H02AB06 prednisolone to an RxNorm Branded Drug such as prednisolone 25 MG/ML Injectable Solution [Decortin], we then transition upwards in the hierarchy to the corresponding RxNorm Clinical Drug Form like prednisolone Injectable Solution.

This approach allows us to generalize mappings to standardized forms without losing essential ingredient and dose form information.


## Step 3. Expansion of forms

We used Dose Form Groups to add new ATC - RxNorm relationships. 

Dose Form Groups are internal RxNorm classifiers to unite drugs with related dose forms (eg. Oral Tablets and Oral Capsules). We used them to construct links between ATC codes and drugs in oral capsules if the relationship between ATC and drugs in oral tablets exist. 


## Step 4. Data cleaning


### Several validation methods were applied to verify the results.



1. New relationships were compared with the existing pool of relationships. The delta between the two sets has been reviewed semi-automatically.
2. ATC concept names were compared with related drug concept sets to check ingredient matching and matching of routes of administration with drug forms (eg. Oral in ATC vs Oral Tablet in RxNorm).
3. The number of ingredients in ATC and RxNorm concept names was compared to each other to exclude erroneous assignment of multicomponent ATC codes to mono-ingredient drugs and vice versa.


## Step 5. Building new ancestry


### The final step of the data processing is cleaning the relationships for the concept_ancestor table. It has been done with the help of a ranking system.

As ATC does not provide unambiguous classification for every drug on the global market, the ATC 5th - RxNorm drug relationships were ranked to further filter the links. For each RxNorm/RxE drug, only relationships with the highest rank ATC codes were included in concept_ancestor table.

The ranking was arranged as follows:



1. Manual links (COVID-19 vaccines, other vaccines, insulins),
2. Links between mono-ingredient RxNorm/RxE drugs and ATC codes that have one ingredient in their name,
3. Links between two-ingredient RxNorm/RxE drugs and ATC codes that have two ingredients in their name,
4. Links between 3/4-ingredient RxNorm/RxE drugs and ATC codes that have 3/4 ingredients in their name,
5. Links between RxNorm/RxE drugs and ATC codes formulated as “combination of”
6. Links between RxNorm/RxE combo-drugs and ATC codes formulated as “Ingredient A + group B” (such as C07BB04 [acebu](https://athena.ohdsi.org/search-terms/terms/21601712)tolol and thiazides; systemic)
7. Everything else.

For example, the links from the sources for RxNorm drug acebutolol / hydrochlorothiazide Oral Tablet were ranked as follows :


<table>
  <tr>
   <td>atc_code
   </td>
   <td>atc_name
   </td>
   <td>rx_id
   </td>
   <td>rx_name
   </td>
   <td>order
   </td>
  </tr>
  <tr>
   <td>C07BB04
   </td>
   <td>acebutolol and thiazides; systemic
   </td>
   <td>40003424
   </td>
   <td>acebutolol / hydrochlorothiazide Oral Tablet
   </td>
   <td>6
   </td>
  </tr>
  <tr>
   <td>C07AB04
   </td>
   <td>acebutolol; systemic
   </td>
   <td>40003424
   </td>
   <td>acebutolol / hydrochlorothiazide Oral Tablet
   </td>
   <td>7
   </td>
  </tr>
  <tr>
   <td>C03AX01
   </td>
   <td>hydrochlorothiazide, combinations; oral
   </td>
   <td>40003424
   </td>
   <td>acebutolol / hydrochlorothiazide Oral Tablet
   </td>
   <td>7
   </td>
  </tr>
  <tr>
   <td>C03AA03
   </td>
   <td>hydrochlorothiazide; oral
   </td>
   <td>40003424
   </td>
   <td>acebutolol / hydrochlorothiazide Oral Tablet
   </td>
   <td>7
   </td>
  </tr>
</table>


The first link was ranked the highest as this drug can be most precisely classified under “acebutolol and thiazides; systemic”. Only this link was used as hierarchical in concept_ancestor.

**NB!** Since the relationships for ATC codes have been removed only from the concept_ancestor table, they are still available in the concept_relationship table. Therefore, the number of links in these two tables will not match. It is a design choice to provide both specificity (concept_ancestor) and sensitivity (concept_relationships).


# Other information


###  
Main ATC-specific relationships 



<table>
  <tr>
   <td><strong>relationship_id</strong>
   </td>
   <td><strong>reverse</strong>
   </td>
   <td><strong>target vocabulary_id</strong>
   </td>
   <td><strong>description</strong>
   </td>
  </tr>
  <tr>
   <td><strong>Maps to</strong>
   </td>
   <td><strong>Mapped from</strong>
   </td>
   <td>RxNorm | RxNorm Extension
   </td>
   <td>
<ul>

<li>Connects an ATC Class and its Standard semantic equivalent in the form of an active ingredient in order to simplify ETL work). 

<li>Non-hierarchical

<li>Depends on the existence of ‘ATC - RxNorm pr lat' and ‘ATC - RxNorm sec lat’’relationship_ids

<li>Can be assigned to 5th ATC class only
</li>
</ul>
   </td>
  </tr>
  <tr>
   <td><strong>ATC - RxNorm</strong>
   </td>
   <td><strong>RxNorm - ATC</strong>
   </td>
   <td>RxNorm | RxNorm Extension
   </td>
   <td>
<ul>

<li>connects ATC Classes and Drug Products, but not Ingredients

<li>technically non-hierarchical, however, semantically resembles 'Subsumes' - 'Is a’
</li>
</ul>
   </td>
  </tr>
  <tr>
   <td><strong>ATC - RxNorm pr lat</strong>
   </td>
   <td><strong>RxNorm - ATC pr lat</strong>
   </td>
   <td>RxNorm | RxNorm Extension
   </td>
   <td>
<ul>

<li>Connects: 
<ul>
 
<li>Monocomponent ATC Class with its full semantic equivalent in the form of the main active Standard Ingredient
 
<li>the 1st active ingredient of the ATC Polycomponent ATC Class with Standard Ingredient.
</li> 
</ul>

<li>Semantically, it is an equivalent to ‘Maps to’ relationship_id, and usually (except for exemptions) has such a pair in concept_relationship_stage

<li>Non-hierarchical

<li>The presence of this link is a prerequisite for creating a ‘Maps to’ relationship_id.

<li>Can be used for a group of similar ingredients (e.g. senna glycosides, estrogens)
</li>
</ul>
   </td>
  </tr>
  <tr>
   <td><strong>ATC - RxNorm sec lat</strong>
   </td>
   <td><strong>RxNorm - ATC sec lat</strong>
   </td>
   <td>RxNorm | RxNorm Extension
   </td>
   <td>
<ul>

<li>Connects the 2nd active ingredient OR any subsequent active ingredient<strong> </strong>of a Multicomponent ATC Class to Rx/RxE Ingredient.

<li>Non-hierarchical

<li>The presence of this link is a prerequisite for creating a ‘Maps to’ relationship_id.
</li>
</ul>
   </td>
  </tr>
  <tr>
   <td><strong>ATC - RxNorm pr up</strong>
   </td>
   <td><strong>RxNorm - ATC pr up</strong>
   </td>
   <td>RxNorm | RxNorm Extension
   </td>
   <td>
<ul>

<li>Connects the 1st Ingredient Group of a Multicomponent ATC Class to respective Rx/RxE Ingredients.

<li>Applied to a Multicomponent ATC Class, whose name: 
<ul>
 
<li>starts either from an Ingredient Group or the word of ‘^combinations’
 
<li>Contains only one Ingredient Group, which is mentioned somewhere in the middle
</li> 
</ul>

<li>Hierarchical (applied at the post-processing, gives +1 level of separation)

<li>Can be used for well-defined but diverse group of ingredients (e.g. diastase, tree pollen, feather)
</li>
</ul>
   </td>
  </tr>
  <tr>
   <td><strong>ATC - RxNorm sec up</strong>
   </td>
   <td><strong>RxNorm - ATC sec up</strong>
   </td>
   <td>RxNorm | RxNorm Extension
   </td>
   <td>
<ul>

<li>Connects the 2nd Ingredient Group OR any subsequent Ingredient Group OR NOT mentioned and unspecified list of Ingredients which can be in combination with Primary lateral or Primary upward ATC Classes to respective Rx/RxN Ingredients.

<li>Hierarchical (applied at the post-processing, gives +1 level of separation)
</li>
</ul>
   </td>
  </tr>
</table>


 \
<span style="text-decoration:underline;">Possible combinations of ATC-specific relationships used for Ingredients:</span>



1. ATC - RxNorm pr lat + ATC - RxNorm sec lat
2. ATC - RxNorm pr lat + ATC - RxNorm sec up
3. ATC - RxNorm pr up + ATC - RxNorm sec up
4. ATC - RxNorm pr up + ATC - RxNorm sec lat


### Other Relationships


<table>
  <tr>
   <td><strong>relationship_id</strong>
   </td>
   <td><strong>reverse</strong>
   </td>
   <td><strong>target</strong>
<p>
<strong>vocabulary_id</strong>
   </td>
   <td><strong>description</strong>
   </td>
  </tr>
  <tr>
   <td><strong>Drug class of drug</strong>
<p>
<strong>(reverse)</strong>
   </td>
   <td><strong>Drug has drug class</strong>
<p>
<strong>(initial)</strong>
   </td>
   <td>Multilex | RxNorm | RxNorm Extension
   </td>
   <td>
<ul>

<li>Connects ATC and RxN/RxE Drug Products which are mostly represented with Marketed Products

<li>Reverse of initial relationship_id of 'Drug has drug class’

<li>Legacy relationships - are not supported
</li>
</ul>
   </td>
  </tr>
  <tr>
   <td><strong>Is a</strong>
   </td>
   <td><strong>Subsumes</strong>
   </td>
   <td>ATC
   </td>
   <td>
<ul>

<li>Connects a lower ATC Class and higher ATC Class
</li>
</ul>
   </td>
  </tr>
  <tr>
   <td><strong>ATC - SNOMED eq</strong>
<p>
<strong>(reverse)</strong>
   </td>
   <td><strong>SNOMED - ATC eq</strong>
<p>
<strong>(initial)</strong>
   </td>
   <td>SNOMED
   </td>
   <td>
<ul>

<li>Connects ATC Classes and SNOMED Pharma or Biological Products, Physical Objects and Substances 

<li>Non-hierarchical

<li>Is a crosslink between SNOMED and ATC Drug Classes.

<li>Legacy relationships - are not supported
</li>
</ul>
   </td>
  </tr>
  <tr>
   <td><strong>ATC to NDFRT eq</strong>
<p>
<strong>(reverse)</strong>
   </td>
   <td><strong>NDFRT to ATC eq (initial)</strong>
   </td>
   <td>NDFRT
   </td>
   <td>
<ul>

<li>Is a cross-link between ATC Classes and National Drug File - Reference Terminology.

<li>Non-hierarchical

<li>Legacy relationships - are not supported
</li>
</ul>
   </td>
  </tr>
  <tr>
   <td><strong>ATC to VA Class eq</strong>
<p>
<strong>(reverse)</strong>
   </td>
   <td><strong>VA Class to ATC eq (initial)</strong>
   </td>
   <td>VA Class
   </td>
   <td>
<ul>

<li>Non-hierarchical

<li>Is a cross-link between ATC and Veteran Affairs drug classification.

<li>Legacy relationships - are not supported
</li>
</ul>
   </td>
  </tr>
</table>A01AA30	[caries prophylactic agents - combinations; local oral](https://athena.ohdsi.org/search-terms/terms/21600009)