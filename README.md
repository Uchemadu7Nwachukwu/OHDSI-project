# 🏥 Semantic Harmonization Pipeline
## OpenMRS → OMOP CDM Standardized Vocabulary Mapping

<p align="center">

![OMOP](https://img.shields.io/badge/OMOP-CDM%20v6.0-blue)
![OpenMRS](https://img.shields.io/badge/OpenMRS-EHR-green)
![OHDSI](https://img.shields.io/badge/OHDSI-Usagi-orange)
![Healthcare](https://img.shields.io/badge/Healthcare-Interoperability-red)
![Status](https://img.shields.io/badge/Status-Active-success)

</p>

---

## 📖 Overview

Healthcare organizations frequently use localized Electronic Health Record (EHR) systems whose clinical concepts are stored using non-standard terminologies. While suitable for local clinical practice, these proprietary vocabularies present significant challenges for large-scale research, data sharing, and interoperability.

This project demonstrates a **semantic harmonization pipeline** that transforms **OpenMRS** source concepts into **OMOP Common Data Model (CDM v6.0)** standard concepts using the **OHDSI ecosystem**.

The resulting mappings enable healthcare datasets to become interoperable and analytics-ready for observational research, machine learning, and real-world evidence generation.

---

## 🎯 Project Objectives

This repository aims to:

- Standardize OpenMRS clinical concepts
- Improve semantic interoperability
- Support OMOP CDM implementation
- Enable reproducible ETL pipelines
- Demonstrate enterprise clinical data engineering practices
- Facilitate observational health research

---

# 🌍 Why This Project Matters

Healthcare institutions often maintain custom concept dictionaries that differ from internationally accepted standards.

Without semantic standardization, it becomes difficult to:

- Share patient data across institutions
- Perform multi-center observational studies
- Participate in OHDSI research networks
- Build reproducible analytics pipelines
- Develop scalable AI and machine learning models

This repository addresses those challenges by mapping local concepts into internationally recognized healthcare vocabularies.

---

# 🛠 Technology Stack

| Category | Technology |
|-----------|------------|
| Source EHR | OpenMRS |
| Clinical Data Model | OMOP CDM v6.0 |
| Vocabulary Tool | OHDSI Usagi |
| Vocabulary Source | OHDSI Athena |
| Medical Standards | SNOMED CT, RxNorm, LOINC |
| Matching Algorithm | Jaro-Winkler Similarity |
| Output Format | CSV |
| Version Control | Git & GitHub |

---

# 📚 Medical Terminologies

This project maps source concepts into internationally recognized healthcare vocabularies.

| Vocabulary | Purpose |
|------------|---------|
| **SNOMED CT** | Clinical conditions, diagnoses and findings |
| **RxNorm** | Medications and pharmaceutical ingredients |
| **LOINC** | Laboratory tests and clinical measurements |

---

# 📂 Repository Structure

```text
.
├── .gitignore
├── README.md
├── ConceptClassIds.txt
├── DomainIds.txt
├── VocabularyIds.txt
├── vocabularyVersion.txt
├── usagi_mappings.csv
└── condition_mappings.csv
```

---

# 📁 Repository Contents

| File | Description |
|------|-------------|
| `.gitignore` | Excludes temporary and system files |
| `ConceptClassIds.txt` | Restricts mapping to approved OMOP Concept Classes |
| `DomainIds.txt` | Restricts mappings to selected OMOP Domains |
| `VocabularyIds.txt` | Limits searches to SNOMED CT, RxNorm and LOINC |
| `vocabularyVersion.txt` | Documents Athena vocabulary release |
| `usagi_mappings.csv` | Master vocabulary mapping table |
| `condition_mappings.csv` | Condition-specific mappings |

---

# 🔄 Semantic Mapping Workflow

```mermaid
flowchart LR

A[OpenMRS Database]
-->B[Extract Source Concepts]

B
-->C[Download OMOP Athena Vocabulary]

C
-->D[OHDSI Usagi]

D
-->E[Jaro-Winkler Matching]

E
-->F[Clinical Review]

F
-->G[Validated OMOP Concepts]

G
-->H[ETL Pipeline]

H
-->I[OMOP CDM Tables]
```

---

# ⚙ Mapping Methodology

## Step 1 — Source Concept Extraction

Clinical concepts are extracted from the OpenMRS source database, including:

- Diagnoses
- Drug names
- Clinical observations
- Measurements
- Laboratory values

---

## Step 2 — Vocabulary Download

Standard vocabularies are downloaded from the **OHDSI Athena** repository.

Included vocabularies:

- SNOMED CT
- RxNorm
- LOINC

---

## Step 3 — Automated Matching

Concepts are imported into **OHDSI Usagi**.

Usagi performs lexical similarity matching using the **Jaro-Winkler** algorithm and generates candidate OMOP concepts with similarity scores ranging from:

```
0.00 → 1.00
```

---

## Step 4 — Domain Restriction

Candidate mappings are constrained using repository configuration files.

### Domain Filters

```
DomainIds.txt
```

Restricts concepts to:

- Drug
- Condition
- Observation
- Measurement

---

### Concept Class Filters

```
ConceptClassIds.txt
```

Restricts mappings to valid OMOP Concept Classes.

Examples include:

- Clinical Drug
- Ingredient
- Diagnosis
- Procedure

---

### Vocabulary Filters

```
VocabularyIds.txt
```

Restricts searches to:

- SNOMED CT
- RxNorm
- LOINC

---

## Step 5 — Clinical Validation

Automated mappings are manually reviewed to:

- Resolve ambiguous concepts
- Correct false positives
- Validate semantic meaning
- Map orphan concepts

Approved mappings receive the OMOP relationship:

```text
relationship_id = "Maps to"
```

---

# 🚀 Downstream ETL Integration

The generated mapping tables become lookup resources within SQL or PySpark ETL pipelines.

### Drug Mapping

```
OpenMRS Drug
       │
       ▼
usagi_mappings.csv
       │
       ▼
OMOP DRUG_EXPOSURE
```

---

### Condition Mapping

```
OpenMRS Diagnosis
        │
        ▼
condition_mappings.csv
        │
        ▼
OMOP CONDITION_OCCURRENCE
```

---

# 💡 Skills Demonstrated

- Clinical Data Engineering
- Healthcare Interoperability
- OMOP CDM
- OHDSI Ecosystem
- Semantic Harmonization
- Medical Terminology Mapping
- Vocabulary Engineering
- SNOMED CT
- RxNorm
- LOINC
- Clinical ETL Design
- Metadata Management
- Data Governance
- Real-World Data Analytics

---

# 📈 Potential Applications

The standardized outputs generated by this project can support:

- Real-world evidence studies
- Clinical research
- Federated analytics
- Machine learning
- Predictive modeling
- Population health analytics
- Healthcare interoperability initiatives

---

# 📖 References

- OpenMRS
- OHDSI
- OMOP Common Data Model v6.0
- OHDSI Athena
- OHDSI Usagi
- SNOMED CT
- RxNorm
- LOINC

---

# 👨‍💻 Author

## **Uchemadu Nwachukwu**

**MSc Applied Clinical Data Analytics**

Clinical Data Engineer • Clinical Data Analyst • Healthcare Interoperability • OMOP CDM • Real-World Data • Clinical Research

---

## ⭐ If you found this project useful

Please consider giving the repository a **Star** to support the project.
