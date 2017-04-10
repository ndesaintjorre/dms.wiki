# 6 Domain Models Based on the General Observation Classes
## 6.3 Findings
**Vital Signs (VS)**
VS – Description/Overview for Vital Signs Domain Model
Measurements including but not limited to blood pressure, temperature, respiration, body surface area, BMI, height and weight.
**VS – Specification for Vital Signs Domain Model**
vs.xpt, Vital Signs — Findings, Version 3.2. One record per vital sign measurement per time point per visit per subject, Tabulation

| **VariableName** | **VariableLabel** | **Type** | **CT, CodeList or Format** | **Role** | **CDISC Notes** | **Core** | xml |
|---|---|---|---|---|---|---|---|
| STUDYID | Study Identifier | Char |  | Identifier | Unique identifier for a study. | Req | [xml](https://github.com/ndesaintjorre/dms/wiki/Xml-Position-%5BC71148%5D) |
| DOMAIN | Domain Abbreviation | Char | VS | Identifier | Two-character abbreviation for the domain. | Req | [xml](https://github.com/ndesaintjorre/dms/wiki/Xml-Position-%5BC71148%5D) |
| USUBJID | Unique Subject Identifier | Char |  | Identifier | Identifier used to uniquely identify a subject across all studies for all applications or submissions involving the product. | Req | [xml](https://github.com/ndesaintjorre/dms/wiki/Xml-Position-%5BC71148%5D) |
| VSSEQ | Sequence Number | Num |  | Identifier | Sequence Number given to ensure uniqueness of subject records within a domain. May be any valid number. | Req | [xml](https://github.com/ndesaintjorre/dms/wiki/Xml-Position-%5BC71148%5D) |
...
| AEPOS | Vital Signs Position of Subject | Char | ([POSITION](https://github.com/ndesaintjorre/dms/blob/master/cdisc_standard/terminology/sdtm_term_position_c74456)) | Record Qualifier | Position of the subject during a measurement or examination. Examples: SUPINE, STANDING, SITTING. | Perm | [xml](https://github.com/ndesaintjorre/dms/wiki/Xml-Position-%5BC71148%5D) |
