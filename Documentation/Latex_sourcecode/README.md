
# INDUSAFE AI – Project Documentation & Research Report

## 1. Overview

This folder contains the official academic documentation and research report of **INDUSAFE AI**, developed by **Team Vajra** as part of the Machine Learning Projects with Python (CSE4192) minor project.

INDUSAFE AI is an Agentic AI-based industrial monitoring framework envisioned to combine automated industrial anomaly detection, worker safety monitoring, risk assessment and intelligent decision support.

The documentation provides a comprehensive account of the research motivation, literature review, methodology, system architecture, implementation, experimental evaluation, results, limitations and future development roadmap.

## 2. Documentation Contents

This directory contains the final research report in PDF format, its editable LaTeX source files and a compressed archive of the complete source-code package.

### Available Files

| File / Directory | Description |
|---|---|
| `A-105_7th_sem_mlpwp_minor_project_report_2A1.pdf` | Final compiled academic project report. |
| `A-105_Latex_source_folder_2A1.zip` | Compressed archive of the LaTeX source files. |
| `Latex_sourcecode/` | Extracted and editable LaTeX source-code directory. |
| `README.md` | Documentation guide and file descriptions. |

## 3. Final Project Report

**File:** `A-105_7th_sem_mlpwp_minor_project_report_2A1.pdf`

The PDF contains the complete academic documentation of the INDUSAFE AI minor project.

### Major Sections Covered

1. Introduction and research motivation.
2. Problem statement, objectives and research scope.
3. Literature review and related research methodologies.
4. Research gaps and proposed approach.
5. System architecture and workflow.
6. Study A – Industrial Anomaly Detection using PaDiM.
7. Study B – PPE Detection and Compliance using YOLOv8s.
8. Dataset preparation and experimental methodology.
9. Model evaluation, performance metrics and robustness analysis.
10. Application implementation and demonstrations.
11. Results, observations and comparative analysis.
12. Limitations and future major-project roadmap.
13. Conclusion and references.

## 4. LaTeX Source Code

The `Latex_sourcecode/` directory contains the editable source files used to prepare the academic report.

### Directory Structure

```text
Documentation/
│
├── A-105_7th_sem_mlpwp_minor_project_report_2A1.pdf
│
├── A-105_Latex_source_folder_2A1.zip
│
├── README.md
│
└── Latex_sourcecode/
    │
    ├── Coverpage11.tex
    ├── Fig_architecture.png
    ├── Fig_demo_mason.png
    ├── Fig_demo_quarry.png
    ├── Fig_demo_workers.png
    ├── Fig_padim_heatmaps.png
    ├── MLPwP_Project_Report_Combined.tex
    ├── README.md
    ├── logo.png
    └── main.tex
```

### Description of Important Files

| File | Purpose |
|---|---|
| `main.tex` | Main LaTeX document entry point. |
| `MLPwP_Project_Report_Combined.tex` | Combined project report source. |
| `Coverpage11.tex` | Cover-page formatting and content. |
| `Fig_architecture.png` | Proposed system architecture illustration. |
| `Fig_demo_mason.png` | Application demonstration image – construction site. |
| `Fig_demo_quarry.png` | Application demonstration image – quarry environment. |
| `Fig_demo_workers.png` | Worker safety monitoring demonstration. |
| `Fig_padim_heatmaps.png` | PaDiM anomaly detection heatmap illustrations. |
| `logo.png` | Institutional/project logo resource. |

## 5. How to Access the Report

### PDF Version
Open `A-105_7th_sem_mlpwp_minor_project_report_2A1.pdf` to read or share the final report directly.

### LaTeX Source Version
1. Download `A-105_Latex_source_folder_2A1.zip` or browse the `Latex_sourcecode/` directory.
2. Extract the ZIP archive if downloaded.
3. Open the source folder using a LaTeX-compatible editor such as VS Code with LaTeX Workshop or Overleaf.
4. Ensure all image assets and referenced source files are available.
5. Open `main.tex` and inspect its document structure and included files.
6. Compile using the appropriate LaTeX engine and dependencies specified in the source.

**Note:** The source files are provided to facilitate editing, maintenance and future updates to the project report. The existing PDF represents the final compiled version submitted for the minor project.

## 6. Research Components Documented

### Study A – Industrial Anomaly Detection
- PaDiM-based normal-only anomaly detection.
- Frozen ImageNet-pretrained ResNet-18 feature extraction.
- Mahalanobis-distance-based anomaly scoring.
- Image-level and pixel-level evaluation.
- Anomaly heatmap visualisation and robustness testing.

### Study B – Worker Safety Monitoring
- YOLOv8s-based helmet and safety-vest detection.
- Separate person detection.
- Geometric person-to-PPE association.
- Worker-level compliance estimation.
- Robustness, generalisation and inference-speed evaluation.

## 7. Future Documentation Scope

As INDUSAFE AI progresses towards its major-project phase, this directory can be extended with:

- Updated research reports.
- Additional experimental results.
- Comparative model evaluation.
- Agentic AI architecture documentation.
- System integration and deployment documentation.
- Updated technical specifications and references.

## 8. Team Vajra – Roles and Responsibilities

| Team Member | Responsibilities |
|---|---|
| **Priyanshu Pratik** | Team Lead, PaDiM Anomaly Detection, PPT Preparation, Overall Project Management and Roadmap Supervision. |
| **Tushar Mallick** | YOLOv8s Implementation and PPE Detection. |
| **Aditya Prasad Mishra** | Project Report Preparation and LaTeX Documentation. |
| **Sarbajeet Sahoo** | Bug Fixing and Image Deployment. |

## 9. Academic Information

- **Project:** INDUSAFE AI
- **Course:** Machine Learning Projects with Python (CSE4192)
- **Department:** Computer Science and Engineering
- **Specialisation:** Artificial Intelligence and Machine Learning
- **Institution:** ITER, Siksha 'O' Anusandhan (Deemed to be University), Bhubaneswar
- **Project Supervisor:** Dr. Abdul Atif Khan, Assistant Professor

---

**INDUSAFE AI | TEAM VAJRA**

*Intelligent Vision for Safer Workplaces and Defect-Free Production.*
