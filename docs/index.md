# NUH COSD Research Metadata

This site is the **data dictionary and metadata reference** for the Cancer Outcomes and Services Dataset (COSD) research dataset from **Nottingham University Hospitals NHS Trust (NUH)**, one of the largest acute NHS trusts in England, serving a population of approximately 2.5 million across Nottinghamshire and surrounding counties.

The pages here describe the dataset's structure: its fields, data types, permitted values, and coding standards. The dataset is a pseudonymised research view; access to the data requires a formal data access request.

---

## Dataset

### [Cancer Outcomes and Services Dataset (COSD)](schema/index.md)

> **Full cancer pathway · Nottinghamshire**

Patient-level records spanning the cancer care pathway at NUH.

**What it contains:**

| Domain | Detail |
|---|---|
| Patient | Pseudonymised NHS number and unique record ID, year and month of birth, gender, sexual orientation, ethnicity, GP practice, LLSOA |
| Referral and first seen | Source of referral, dates of first outpatient appointment and first cancer specialist review, organisation identifiers |
| Diagnosis | Primary ICD-10 diagnosis, ICD-O-3 morphology and topography, SNOMED CT diagnosis code, basis of diagnosis, tumour laterality, grade of differentiation, Ki-67, performance status |
| Non-primary pathway | Date of recurrence/relapse, original ICD-10 diagnosis, metastatic type and site (recurrence and progression), method of relapse detection, transformation morphology |
| Staging | Pre-treatment and integrated TNM stage (T/N/M categories and overall grouping), TNM edition and version, site-specific staging, staging organisation and date |
| Diagnostic procedures | Up to 3 procedures: OPCS-4 and SNOMED CT procedure codes, sentinel node biopsy outcome, organisation, date |
| Pathology | Secondary diagnoses, familial cancer syndrome, functional syndrome classification, metastatic type and site at diagnosis |
| Treatment | Up to 4 treatment episodes: modality, intent, adjunctive therapy, start and end dates, surgical procedures (OPCS-4 and SNOMED CT), surgeon identifiers, ASA score, surgical access, discharge destination |
| Observations | Height, weight, and BMI (up to 2 occasions) |
| Lifestyle | Tobacco smoking status and cessation, alcohol history, diabetes, menopausal status, physical activity |
| Holistic needs assessment | Assessment offered, care plan status and date, point of pathway, staff role (up to 2 assessments) |
| MDT | MDT discussion date, cancer care plan intent, planned treatment types, reason for no treatment; up to 10 MDT meetings with type and date |
| Acute oncology | Up to 3 acute oncology assessments: date, location, patient type, outcome |
| Laboratory results | LDH, beta-hCG, and AFP values (up to 3 occasions) |
| Imaging | Up to 10 imaging episodes: NICIP and SNOMED CT codes, modality, anatomical site, laterality, outcome, report text |

**Coding standards:** ICD-10, ICD-O-3, SNOMED CT, OPCS-4, NICIP

---

## Geographic and Temporal Coverage

| Dataset | Geography | Start | End | Frequency |
|---|---|---|---|---|
| COSD | Nottinghamshire, England | January 2024 | Ongoing | TBC |
