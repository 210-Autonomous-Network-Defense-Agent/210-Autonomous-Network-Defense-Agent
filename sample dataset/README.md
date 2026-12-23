# Main Capstone Dataset
## Unraveled (DAPT2021) — Curated Edition

### 1. Purpose

This is the primary dataset for the capstone project:

Autonomous Network Defense Agent:
An Explainable AI-Based System for Threat Detection and Adaptive Response.

It contains three data sources:
- Host logs
- Network flows
- Snort intrusion detection alerts

The sources remain in separate files and retain their original formats.
They are not merged into one CSV.

### 2. Dataset Summary

| Source | Records |
|---|---:|
| Host logs | 800,000 |
| Network flows, including 2 exceptions | 700,000 |
| Snort alerts | 2,751 |
| Total | 1,502,751 |

Disk usage at the time of integrity verification: approximately 694 MB.

### 3. Directory Structure

host/
  audit/
  auth/
  filebeat/
  syslog/
  windows/

network/
  Original period folders and CSV filenames
  exceptions/
    irregular_attack_records.jsonl

snort/
  alert_json.txt

metadata/
  sampling_plan.csv
  sampling_plan_summary.txt
  selection_execution_summary.txt
  excluded_network_irregular_normal_summary.csv

### 4. Source Data

Original dataset: Unraveled (DAPT2021).

The original extracted source directory was:
Unraveled-processed/

Original files were not modified during curation.

### 5. Host Log Selection

Original host records: 1,670,297
Original files: 59

Selected records:
- Normal records sampled: 798,774
- Non-normal labelled records retained: 518
- Parsing-exception records retained: 708
- Total: 800,000

Normal records were sampled proportionally across the original
host files.

All identifiable non-normal records and all parsing-exception
records were retained.

The original Linux and Windows log formats were preserved.

Known source-format limitations:
- Some Windows files have headers containing 5 or 9 fields
  while their records contain 10 fields.
- Some Windows security records contain 6 fields, with the
  event description, labels and multiline details embedded
  in a field.
- These inconsistencies were not silently repaired.

### 6. Network Flow Selection

Original network records: 6,877,157
Original CSV files: 173

Original field-width distribution:
- 89 fields: 6,863,988 records
- 90 fields: 11,676 records
- 99 fields: 6 records
- 102 fields: 4 records
- 104 fields: 1,481 records
- 107 fields: 2 records

Selected network records:
- Normal records sampled: 602,757
- Correctly structured non-normal records retained: 97,241
- Irregular attack records retained separately: 2
- Total: 700,000

The analysis-ready network CSV files retain their original
89 column names, column order and values.

Two irregular attack records are preserved in:
network/exceptions/irregular_attack_records.jsonl

A total of 13,167 irregular normal records were excluded
from the analysis-ready network CSV files. Their counts
and original source filenames are documented in:
metadata/excluded_network_irregular_normal_summary.csv

### 7. Snort Alert Generation

Input:
Original NIDS packet capture: all_snort

Detection engine:
Snort 3.13.2.0

DAQ version:
3.0.29.0

Rules:
Snort 3 Community Ruleset

Generated output:
snort/alert_json.txt

Validated alert count: 2,751

Protocol distribution:
- ICMP: 2,270
- UDP: 321
- TCP: 160

All generated alerts have action "allow". These are passive
detection results, not evidence that Snort blocked traffic.

The alerts are signature matches and should not independently
be treated as confirmed ground truth.

The original PCAP was not modified.

### 8. Sampling Methodology

Sampling seed: 42

Selection procedure:
1. Retain identifiable non-normal host records.
2. Retain host records with parsing issues in original form.
3. Sample normal host records proportionally by source file.
4. Retain all correctly structured non-normal network records.
5. Sample normal network records proportionally by source file.
6. Preserve the two irregular network attack records separately.
7. Retain all validated Snort alert records.

Proportional quotas were allocated using the largest-remainder
method. Within each source file, normal record selection was
deterministic and used a SHA-256-derived per-file seed.

The sampling plan and execution counts are documented in
the metadata directory.

The source proportions and label distributions are not
artificially balanced. The resulting dataset is a curated
engineering sample for a feasible academic prototype, not a
claim of statistical representation of all enterprise networks.

### 9. Data Integrity

The independent read-only integrity audit verified:

- All 59 host files.
- All 173 network CSV files.
- Individual record quotas.
- Original filenames and directory hierarchy.
- Original column names and order.
- Exact selected record contents using SHA-256 fingerprints.
- Host and network label counts.
- Source and output field-width distributions.
- Both irregular network attack exceptions.
- Network exclusion documentation.
- Validity and required attributes of all Snort JSON records.
- Final combined record count of 1,502,751.

Audit result:
MAIN CAPSTONE DATASET INTEGRITY VERIFIED.

### 10. Important Limitations

- Host and network class distributions are imbalanced.
- Some original Windows and Linux log formats are inconsistent.
- Some network records have inconsistent CSV field widths.
- Snort alerts represent rule detections and may include
  false positives.
- Snort alert timestamps do not explicitly encode the year
  or timezone in the generated JSON field.
- The three sources have not been globally correlated or
  merged during this curation process.

These limitations should be considered during preprocessing,
model development and evaluation.

### 11. Preservation

The original Unraveled source dataset remains unchanged.

The curated edition is the main dataset intended for
subsequent capstone development.
