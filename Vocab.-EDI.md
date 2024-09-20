# EDI
EDI (Electronic Data Interchange) is a code system for the reimbursement or claim data in South Korea. EDI maps to standard reference terminologies such as SNOMED CT, LOINC, and RxNorm. EDI updates the dictionary on a monthly basis.

OMOP implementation of EDI vocabulary is curated by Seng Chan You and Yiju Park. More detailed information about the EDI is available from the [publication](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7921574/) in Healthcare Informatics Research by Yeonchan Seong et all.

## Sources
All source files are provided by HIRA (Health Insurance Review & Assessment Service) [[1](https://www.hira.or.kr/rc/insu/insuadtcrtr/InsuAdtCrtrList.do?pgmid=HIRAA030069000400&WT.gnb=%EB%B3%B4%ED%97%98%EC%9D%B8%EC%A0%95%EA%B8%B0%EC%A4%80)]

## Transformation
The procedures for transforming Concepts from the source to the OMOP Standard Vocabularies can be found [on the OHDSI GitHub](https://github.com/OHDSI/Vocabulary-v5.0/tree/master/EDI).

## Domains
The EDI concepts have separate vocabularies for drugs, devices, and medical services. These three domains have no unified system in the EDI vocabulary.
A complete list of valid EDI codes in each of these three domains is independently released with a description every month.

Medical services are too broad for the OHDSI Standard Vocabularies, so we subclassified them into procedure and measurement to match the OHDSI domains.
Since the three domains are independent, there might be cases where EDI codes overlap. In such instances, we typically prioritize procedures and measurements for loading.
|Domain|Notes|
|------|-----|
|Drug|
|Device|
|Procedure|
|Measurement|

## Standard Concepts
All EDI concepts are Non-standard as they are being mapped to Standard concepts.