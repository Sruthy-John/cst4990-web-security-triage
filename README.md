# CST4990 | Web Security Findings Triage

**Sruthy John** · MSc Cyber Security and Pen Testing · Middlesex University Dubai

This Python project brought web security evidence from OWASP ZAP, Nmap, and Burp Suite Community Edition into a single risk-ranked report. I evaluated it using DVWA and OWASP Juice Shop in a controlled laboratory.

## What I built

- Normalized tool outputs into a shared format while preserving source attribution and evidence references.
- Grouped related records by target and issue category, and applied an exact-duplicate rule to remove repeated rows.
- Ranked findings using a weighted score for severity (40%), exploitability (30%), confidence (20%), and impact (10%).
- Produced ranked CSV and JSON reports and text summaries for analyst review.

ZAP supplied automated web alerts, Nmap provided service observations, and Burp Suite Community Edition supplied manually collected HTTP observations. Selected findings were reviewed manually.

## Run the correlation example

Requires Python 3.8 or later. The script uses only the standard library, so no packages need installing.

The included Python script groups and deduplicates saved normalized findings. The sample data is synthetic. The historical results below describe the wider dissertation framework.

```bash
python3 fresh_correlation.py --input-json examples/normalized_findings.json --output-dir output --target-name "Sample app" --timestamp demo
```

Expected result: 3 input records, 1 duplicate removed, and 2 retained records. The script writes CSV and JSON reports and a CSV group summary.

## Results

### Dissertation evaluation

| Measure | Result |
| --- | --- |
| Standalone ZAP baseline | 29 raw alerts (11 DVWA, 18 Juice Shop) |
| Evaluation sample | 12 normalized records (8 ZAP, 2 Nmap, 2 Burp) |
| Correlation | 9 groups containing all 12 records, giving 25% fewer units for grouped review |
| Exact duplicate rows removed | 0 of 12 |
| Manual validation | 3 of 3 selected findings confirmed |
| Report-review time | 715.02 s for separate reports and 53.79 s for the consolidated report, a 92.48% reduction in one trial |

The evaluation used a purposive sample without a formal selection rule. The timing measured report review only. The project demonstrated evidence integration, prioritization, and reporting. Detection gains and generalizable time savings remained unverified.

### Fresh demonstration run · 22 September 2026

| Measure | DVWA | OWASP Juice Shop | Combined |
| --- | ---: | ---: | ---: |
| Normalized input records | 118 | 597 | 715 |
| Records consolidated or removed | 79 | 135 | 214 |
| Final finding records | 39 | 462 | 501 |
| Reduction after grouping and deduplication | 66.95% | 22.61% | 29.93% |
| High-priority records | 2 | 112 | 114 |
| Medium-priority records | 27 | 138 | 165 |
| Low-priority records | 10 | 212 | 222 |

Final finding records include scanner alerts, service observations, and manual entries. The reduction rate uses normalized input records as its denominator.


## Demo screenshots

![OWASP ZAP standalone baseline report showing alert types, risk levels, and counts](screenshots/zap-baseline-alert-types.webp)

The illustrated ZAP report is baseline scanner evidence. The fresh framework run totals and reduction rates are documented in the results table above.

![Dissertation evaluation showing all 12 ranked records and a top risk score of 3.8](screenshots/dissertation-ranked-findings.png)

This terminal preview shows the **12-record dissertation evaluation**. The highest ranked finding scored **3.8 out of 4**.

![Step 14 evaluation summary showing 715 input records, 214 records consolidated or removed, and 501 final findings](screenshots/final-evaluation-summary.webp)

The Step 14 summary reports 118 DVWA input records and 597 Juice Shop input records, for 715 total. It reports 214 records consolidated or removed after grouping and deduplication (29.93%, displayed as approximately 29.9%) and 501 final records.

## Repository contents

| Path | Purpose |
| --- | --- |
| `fresh_correlation.py` | Correlation and exact-duplicate removal for normalized findings |
| `examples/normalized_findings.json` | Synthetic sample input |
| `screenshots/` | Evidence images used in this README |

All testing was performed on intentionally vulnerable applications in an isolated lab.
