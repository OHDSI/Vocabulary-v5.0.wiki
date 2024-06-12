# EDI
EDI(Electronic Data Interchange) is a code system for the reimbursement or claim data in South Korea. EDI maps to standard reference terminologies such as SNOMED CT, LOINC, and RxNorm. EDI updates the dictionary on a monthly basis.

## Sources
All source files are provided by HIRA(Health Insurance Review & Assessment Service)[[1](https://www.hira.or.kr/rc/insu/insuadtcrtr/InsuAdtCrtrList.do?pgmid=HIRAA030069000400&WT.gnb=%EB%B3%B4%ED%97%98%EC%9D%B8%EC%A0%95%EA%B8%B0%EC%A4%80)]
### Domains
The EDI concepts have separate vocabularies for drugs, devices, and medical services. These three domains have no unified system in the EDI vocabulary.
A complete list of valid EDI codes in each of these three domains is independently released with a description every month.

Medical services is too broad for the OHDSI Standard Vocabularies, so we subcalssified into procedure and measurement to match the OHDSI domains.
Since the three domains are independent, there might be cases where EDI codes overlapped. In such instances, we typically prioritize procedures and measurements for loading.
|Domain|Notes|
|------|-----|
|Drug|
|Device|
|Procedure|
|Measurement|

## Standard Concepts
All EDI concepts are Non-standard as they are being mapped to Standard concepts.