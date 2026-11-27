# ECC Assessment Lab

**A browser-based cybersecurity compliance assessment and learning tool based on selected controls from the Saudi National Cybersecurity Authority (NCA) Essential Cybersecurity Controls (ECC-2:2024).**

ECC Assessment Lab helps users explore selected cybersecurity controls, evaluate implementation status, identify potential gaps, track evidence, and understand candidate mappings to ISO/IEC 27001:2022.

> **Disclaimer:** This is an independent, fictional learning and portfolio project. It is not an official NCA assessment tool, compliance rating, or certification. It is not affiliated with or endorsed by the NCA or any real organization. All sample data is fictional.
> 
link: https://saadali102.github.io/NCA-ECC-Assessment-lab/

## Overview

The project provides a practical environment for understanding how cybersecurity control assessments can be performed and documented.

Users can assess selected ECC controls, record evidence references, review potential gaps, and track remediation activities through a browser-based dashboard.

## Key Features

- **Control Assessment:** Assess 19 selected controls across five sub-domains using Yes, Partly, No, and N/A responses.
- **Readiness Dashboard:** View an illustrative readiness score, assessment progress, and identified control gaps.
- **Evidence Tracking:** Review suggested audit evidence and record where supporting evidence is maintained.
- **Evidence Validation:** Identify controls marked Yes that do not have an evidence reference.
- **ISO 27001 Mapping:** Explore candidate cross-references to ISO/IEC 27001:2022, including Strong/Partial fit labels and areas where ECC requirements go further.
- **Implementation Tracking:** Track Documented, Implemented, and Reviewed stages to determine control status.
- **Cloud Applicability:** Manage cloud applicability through a checkbox. When cloud applicability is disabled, controls under sub-domain 4-2 are marked N/A.
- **Remediation Tracking:** Review assessment gaps and maintain a remediation list.
- **Risk Register:** Explore a sample cybersecurity risk register.
- **Assessment Reporting:** Generate a printable assessment report.
- **Backup and Restore:** Export and restore assessment data using copy-and-paste functionality.

## ECC-2:2024 Assessment Scope

The current version covers 19 selected controls across five sub-domains:

| ECC Domain | Sub-domain | Coverage |
|---|---|---|
| 1 | 1-1: Cybersecurity Strategy | Included |
| 1 | 1-3: Cybersecurity Policies and Procedures | Included |
| 1 | 1-5: Cybersecurity Risk Management | Included |
| 4 | 4-1: Third-Party Cybersecurity | Included |
| 4 | 4-2: Cloud Computing and Hosting Services | Included |

**Scope limitation:** This project covers only 19 selected controls. It does not represent a complete ECC-2:2024 assessment. Domains 2 (Cybersecurity Defense) and 3 (Cybersecurity Resilience) are not currently included.

## Readiness Scoring Methodology

The dashboard calculates an illustrative readiness score using the following scoring model:

| Assessment Response | Score |
|---|---:|
| Yes | 100 |
| Partly | 50 |
| No | 0 |
| N/A | Excluded |
| Unanswered | Excluded |

The score is calculated using applicable controls with recorded responses. N/A and unanswered controls are excluded from the calculation.

**Important:** The readiness score is an indicative practice metric, not an official NCA compliance score or certification result.

## Technology and Data Handling

- **Platform:** Browser-based application
- **Access:** Open `index.html` directly in a web browser
- **Installation:** No installation or server required
- **Storage:** Browser Local Storage
- **Data Transfer:** Assessment data is not uploaded to a remote server
- **Backup:** Copy-and-paste backup and restore functionality

All assessment responses are stored locally in the browser. Clearing browser data may remove saved assessment information, so use the backup feature when needed.

Do not enter real customer information, confidential documents, sensitive organizational data, or production security information.

## Getting Started

### 1. Clone the Repository

```bash
git clone <your-repository-url>
```

### 2. Open the Project

Navigate to the project directory:

```bash
cd <project-folder>
```

### 3. Launch the Application

Open `index.html` directly in your preferred web browser.

No additional installation, backend, or server configuration is required.

## Assessment Methodology and Limitations

- Control questions are paraphrased from ECC-2:2024 and should be checked against the authoritative source.
- ISO/IEC 27001:2022 cross-references are candidate mappings developed for learning purposes.
- Strong and Partial fit labels represent the project's own mapping judgments and require independent validation.
- Evidence suggestions are illustrative and do not constitute an official NCA evidence checklist.
- The application does not perform automated technical testing or independently verify organizational controls.
- The assessment results depend on the responses and evidence references entered by the user.

The authoritative reference is the NCA ECC-2:2024 publication available through the [National Cybersecurity Authority](https://nca.gov.sa). The Arabic version is the binding version.

## Roadmap

Planned improvements include:

- [ ] Add Asset Management (2-1).
- [ ] Add Identity and Access Management (2-2).
- [ ] Add Incident Management (2-13).
- [ ] Introduce an assessment methodology and sources page.
- [ ] Add assessment history and readiness trends.
- [ ] Expand coverage to additional ECC domains and controls.

## Project Purpose

This project was developed to demonstrate practical understanding of:

- Cybersecurity Governance, Risk, and Compliance (GRC).
- Regulatory control assessment.
- Audit evidence collection and validation.
- Cybersecurity risk identification and remediation.
- ISO/IEC 27001:2022 control mapping.
- Compliance assessment reporting.

## Author

**Saad Ali**  
GRC Analyst | Cybersecurity Governance & Compliance
· [GitHub](https://github.com/saadali102)

---

*Built as an independent cybersecurity GRC learning and portfolio project.*
