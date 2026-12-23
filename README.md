# 🛡️ Autonomous Network Defense Agent
### An Explainable AI-Based System for Threat Detection and Adaptive Response

An intelligent network defense system that combines Machine Learning, evidence correlation, Explainable AI, and controlled response mechanisms to detect, investigate, and respond to suspicious network activities.

## 📌 Project Overview

Traditional intrusion detection systems primarily identify suspicious activities based on predefined rules or machine-learning predictions. However, detecting an anomaly alone is not sufficient to make reliable security decisions.

Our proposed system combines Machine Learning with **LEAG (Lineage-Aware Evidence-to-Action Gate)** to correlate related host and network records, construct evidence graphs, and assess the strength of supporting evidence.

An LLM API generates human-readable investigation summaries, while deterministic Python rules control response authorization to ensure safe and explainable decisions.

## 🎯 Key Objectives

- Detect suspicious network activities using Machine Learning.
- Correlate related host and network events.
- Build evidence graphs to understand relationships between records.
- Maintain evidence lineage and assess investigation confidence.
- Generate understandable incident explanations using an LLM API.
- Enforce controlled and explainable response decisions.

## 🏗️ System Architecture

```text
 Network Traffic       Host Logs
       |                  |
       +--------+---------+
                |
                v
       ML-Based Detection
          (Random Forest)
                |
                v
       LEAG Evidence Engine
                |
       +--------+---------+
       |                  |
  Evidence Search    Relationship
       |              Analysis
       +--------+---------+
                |
                v
          Evidence Graph
                |
                v
       Evidence Assessment
                |
                v
          LLM API
     (Readable Explanation)
                |
                v
    Deterministic Python Rules
                |
                v
       Response Authorization
                |
       +--------+---------+
       |        |         |
     Allow   Approval    Deny
             Required
```

## ⚙️ Core Components

### 1. Machine Learning Detection
- Uses Random Forest as the baseline classification model.
- Identifies suspicious patterns in network traffic.
- Produces predictions for further investigation.

### 2. LEAG – Evidence Correlation
- Searches related host and network records.
- Establishes relationships between security events.
- Constructs evidence graphs.
- Tracks evidence lineage and supporting information.
- Assesses the strength of investigation evidence.

### 3. LLM-Based Explanation
- Uses an LLM API to convert technical findings into readable summaries.
- Helps analysts understand detected incidents.
- Provides context for investigation results.

### 4. Deterministic Response Control
- Uses Python-based decision rules.
- Evaluates evidence before allowing a response.
- Supports Allow, Require Human Approval, and Deny decisions.
- Prevents the LLM from independently authorizing security actions.

## 📊 Dataset

**DAPT2021 Dataset**

The project uses host-based logs and network-flow records for threat detection and evidence correlation.

- Host logs: Approximately 800,000 records across 59 files.
- Network flows: Approximately 700,000 records across 173 CSV files.
- Network-flow features: 89 columns.

## 🛠️ Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Python |
| Machine Learning | Scikit-learn |
| ML Algorithm | Random Forest |
| Data Processing | Pandas, NumPy |
| Evidence Correlation | LEAG |
| Evidence Representation | Graph-based relationships |
| AI Explanation | LLM API |
| Response Control | Python Rule Engine |
| Version Control | Git & GitHub |

## 🔄 Project Workflow

1. Collect host logs and network-flow records.
2. Preprocess and prepare the dataset.
3. Detect suspicious network activities using the ML model.
4. Search for related host and network evidence.
5. Build an evidence graph using LEAG.
6. Assess evidence relationships and investigation confidence.
7. Generate a readable incident summary using an LLM API.
8. Apply deterministic Python rules to determine the permitted response.
9. Present the investigation and response decision.

## 👥 Project Team

**Team 210 – Capstone Project**

| Team Member | Role |
|---|---|
| Sohel Mahibubasa Chapparband | Team Member |
| Durugesh | Team Member |
| Mohammadnoor Sirasgi | Team Member |
| Shreyas Bellad | Team Member |

**Project Guide:** Prof. Sarvanaraju

**Institution:** PES University, Electronic City Campus

**Department:** Computer Science and Engineering

## 🚧 Project Status

Currently under development.

Planned development includes:
- Dataset preprocessing and ML model development.
- LEAG evidence correlation implementation.
- Evidence graph construction and assessment.
- LLM-based incident explanation.
- Deterministic response authorization.
- System integration, testing and evaluation.

## 🔐 Safety and Responsible Use

This project is intended for academic research and controlled cybersecurity experimentation.

Critical response actions require appropriate human approval. LLM-generated explanations do not independently authorize security actions.

## 📄 License

This project is developed for academic and educational purposes.

---

**Autonomous Network Defense Agent**  
*Detect. Investigate. Explain. Respond.*
