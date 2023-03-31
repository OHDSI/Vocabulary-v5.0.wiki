Obsolete (by the source) concepts are usually represented in OMOP vocabularies as deprecated (invalid_reason = ‘D’) and non-standard (standard_concept = NULL. But there are cases when obsolete concepts that cannot be consistently mapped to Standard equivalents still widely persist in the clinical data tables. Since users may need to query them in their studies , there’s a workaround approach applied in OMOP vocabulary system: the concepts turned into Standard and valid, but with the validity end date defined in the past.

Properties of such concepts look like: 


        standard_concept = ‘S’,


        valid_end_date < 2099-12-31,


        invalid_reason IS NULL.

In other words, they are so-called 'zombies', 'dead' but 'resurrected' in terms of validity because of the study needs.

Examples are provided below:


<table>
  <tr>
   <td><strong>concept_id</strong>
   </td>
   <td><strong>concept_code</strong>
   </td>
   <td><strong>concept_name</strong>
   </td>
   <td><strong>concept_class_id</strong>
   </td>
   <td><strong>standard_concept</strong>
   </td>
   <td><strong>valid_end_date</strong>
   </td>
   <td><strong>domain_id</strong>
   </td>
   <td><strong>vocabulary_id</strong>
   </td>
  </tr>
  <tr>
   <td>42740582
   </td>
   <td>0006F
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/42740582">Statin therapy, prescribed (Deprecated)</a>
   </td>
   <td>CPT4
   </td>
   <td>Standard
   </td>
   <td>2005-01-19
   </td>
   <td>Procedure
   </td>
   <td>CPT4
   </td>
  </tr>
  <tr>
   <td>40218366
   </td>
   <td>C1059
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/40218366">Autologous cultrured chondrocytes, implantation, carticel</a>
   </td>
   <td>HCPCS
   </td>
   <td>Standard
   </td>
   <td>2001-06-30
   </td>
   <td>Procedure
   </td>
   <td>HCPCS
   </td>
  </tr>
  <tr>
   <td>42896034
   </td>
   <td>037K0F6
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/42896034">Dilation of Right Internal Carotid Artery, Bifurcation, with Three Intraluminal Devices, Open Approach (Deprecated)</a>
   </td>
   <td>ICD10PCS
   </td>
   <td>Standard
   </td>
   <td>2020-09-30
   </td>
   <td>Procedure
   </td>
   <td>ICD10PCS
   </td>
  </tr>
  <tr>
   <td>2006317
   </td>
   <td>84.58
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/2006317">Implantation of interspinous process decompression device</a>
   </td>
   <td>Procedure
   </td>
   <td>Standard
   </td>
   <td>2014-09-30
   </td>
   <td>Procedure
   </td>
   <td>ICD9Proc
   </td>
  </tr>
</table>


 

As at the [v20220829_major](https://github.com/OHDSI/Vocabulary-v5.0/releases/tag/v20220829_1661776786) release the number of standard but deprecated (by the source) concepts is following:


<table>
  <tr>
   <td><strong>Vocabulary</strong>
   </td>
   <td><strong>Count</strong>
   </td>
  </tr>
  <tr>
   <td>CPT4
   </td>
   <td>1862
   </td>
  </tr>
  <tr>
   <td>Gemscript
   </td>
   <td>7094
   </td>
  </tr>
  <tr>
   <td>HCPCS
   </td>
   <td>2905
   </td>
  </tr>
  <tr>
   <td>ICD10PCS
   </td>
   <td>4271
   </td>
  </tr>
  <tr>
   <td>ICD9Proc
   </td>
   <td>5
   </td>
  </tr>
</table>

