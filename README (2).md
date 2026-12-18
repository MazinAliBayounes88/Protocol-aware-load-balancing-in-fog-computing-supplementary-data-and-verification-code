# Protocol-aware load balancing in fog computing: supplementary data and verification code

Supplementary material for the systematic review

> **Toward Protocol-Aware Load Balancing in Fog Computing: A Systematic Review of Learning-Based and Meta-Heuristic Techniques**
> Mazin Ali Bayounes and Abdullah Marish Ali, King Abdulaziz University, Jeddah, Saudi Arabia.

**Paper:** _link or DOI to be added after publication._

The review covers **93 peer-reviewed journal articles** (January 2022 – October 2026) on load balancing, task offloading, scheduling and resource allocation in fog computing that use machine learning, deep learning, reinforcement learning, federated learning or meta-heuristics. Each study is coded against five decision-making parameters: data volume, traffic, used protocol, computational resources and workload. The search and selection follow PRISMA 2020.

This repository holds the study-level tables behind every count in the review, the four figure files, and a script that recomputes the reported counts from the tables.

## Contents

```
.
├── data/
│   ├── Supplementary_Tables_S1-S4.xlsx   the workbook (sheets below); formulas kept
│   └── csv/                              the same sheets as UTF-8 CSV (values only)
├── figures/                              Fig. 1 to Fig. 4 of the review (PNG)
├── expected/reported_values.csv          the numbers printed in the review, to check against
├── scripts/
│   ├── recompute_counts.py               recomputes the counts and compares them
│   ├── export_csv.py                     workbook -> data/csv/
│   └── manifest.py                       writes / checks SHA256SUMS
├── SHA256SUMS                            SHA-256 of every file in the repository
├── CITATION.cff
├── requirements.txt
└── Makefile                              make verify | make csv | make manifest
```

## Quick start

```bash
git clone <repository-url>
cd <repository-folder>
python -m pip install -r requirements.txt
python scripts/recompute_counts.py          # recompute the counts and compare with the review
python scripts/manifest.py --check          # confirm the files are unchanged (SHA-256)
```

Expected end of the first command: `ALL 281 CHECKS PASSED.` The command exits with status 1 and lists every failing check otherwise. Add `-v` to list every single check.

**Verification status.** The checks were last run on 2026-12-18 on Linux with Python 3.13.18 and openpyxl 3.1.5, once with pandas 3.0.5 and once with pandas 2.3.3: 281 of 281 passed each time, and `export_csv.py` wrote identical CSV files with both. Windows, macOS and other library versions were not tested. A deliberately altered copy of the workbook (one protocol code flipped) and a deliberately wrong reported value both made the script fail, as they should.

## What the script checks

| Group | Checks | What is compared |
|---|---|---|
| Corpus | 12 | 93 studies; 30 from Round 1 and 63 from Round 2; the four algorithmic families; studies per year (Fig. 3) |
| Table 11 | 20 | Yes / Partial / No counts and the share of Yes for the five parameters |
| Table 12 | 55 | Yes counts and shares per algorithmic family |
| Table 13 | 20 | Role of energy (objective / metric only / not considered) per family |
| Table 19 | 60 | The sensitivity analysis: all studies, Round 1, Round 2, and without the nine borderline-scope studies; strict and broad reading of "used protocol" |
| Other counts | 9 | Real-hardware studies, platform reporting, numerical results, borderline studies, quality-score minimum and mean, studies with four or more parameters coded Yes |
| RL design | 9 | The 36 deep-RL studies: counts of the state, action and reward features behind Table 18 |
| Fig. 2 | 23 | Every box of the PRISMA flow, recomputed from sheet S2 (typed inputs) and the 157 rows of sheet S3 |
| `Check_Counts` | 51 | Every Excel formula of the workbook's own check sheet is re-evaluated in Python and compared with the value Excel stored and with the value typed from the manuscript |
| Consistency | 22 | Unique references and DOIs; codes are Yes/Partial/No; QA total equals QA1 + … + QA6; every study is above the 3.0 threshold; the same studies appear in S1, S3 and S4 |

The file `expected/reported_values.csv` was transcribed from the review (Tables 5, 11, 12, 13, 14, 15 and 19, the numbers in Fig. 2 and in the text) by reading the manuscript's tables programmatically, not by retyping them; the column `source` says where each value comes from. Tables 6–10 (study coding) and Table 18 (RL design) were also compared cell by cell with sheets S1 and S4 when this repository was prepared (651 coded cells and 180 cells, no difference apart from the formatting of author names); that one-off comparison is not part of the shipped script because it needs the manuscript file.

**Rounding.** Percentages in the review are rounded to whole numbers with halves rounded to the nearest even number (Python's `round`). Three shares fall exactly on .5: 13/40 = 32.5 % is printed as 32 %, 25/40 = 62.5 % as 62 %, and 27/40 = 67.5 % as 68 %. Conventional half-up rounding would print 33 %, 63 % and 68 %. The script follows the review and prints a note listing these cases.

**What the script does not do.** It shows that the numbers in the review follow from the coded tables. It does not judge whether a study was coded correctly: coding and quality scoring were done by one coder in a single pass against a predefined template, with no independent second coder, so no agreement statistic exists (see the limitations section of the review). The qualitative tables (16, 17, 20, 21) and the platform and metric classes of Tables 14 and 15 are not recomputed, except the "no platform reported" and "energy consumption" rows. Round 1 has no per-record screening log; only its aggregate numbers (sheet S2) are available.

## The workbook

`data/Supplementary_Tables_S1-S4.xlsx` has six sheets. A title and a note sit above each table; the column names are in row 4 of S1–S4 (row 3 of `Check_Counts`), and the CSV files start at that header row.

| Sheet | Rows | Content |
|---|---|---|
| `README` | – | Conventions of the workbook (reproduced below) |
| `S1_Coding` | 93 | One row per included study: bibliographic data, family, algorithm, the five parameters, protocols named, role of energy, platform, metrics, headline result, scope flag, six quality items and their sum |
| `S2_PRISMA` | – | The numbers of the PRISMA 2020 flow for Round 1 and Round 2, with the arithmetic that reconciles every box (formulas) |
| `S3_Round2_Search_Log` | 157 | Round 2 records assessed in full text, with the decision, the first criterion not met and the reason |
| `S4_RL_Design` | 36 | State, action and reward of the 36 deep-RL studies (Table 18), the flags `Net.` and `Prot.`, and six Y/N codes behind the counts of the RL-design section |
| `Check_Counts` | 51 | The counts of the manuscript recomputed with formulas from S1, S3 and S4 |

**Conventions** (from the workbook's `README` sheet):

- Parameter codes: **Yes** = specified, measured or modeled explicitly; **Partial** = mentioned or used indirectly without being a decision variable; **No** = not reported in the study, so the counts of Yes are lower bounds.
- **Used protocol** = Yes requires a protocol or standard of the communication stack (messaging, transport, network or control, link or access) that is part of the modeled or implemented system or whose parameters are used in the model. Federated aggregation, consensus mechanisms, multiple-access techniques and architecture labels named without use are coded Partial. The column `Used protocol (broad reading)` shows the code when these are counted as protocols.
- Quality items QA1–QA6: 0 = not satisfied, 0.5 = partially satisfied, 1 = fully satisfied; inclusion threshold 3.0. The items ask, in order: QA1 are the research objectives clearly stated; QA2 is the method described clearly and reproducibly; QA3 is the evaluation environment explicitly specified; QA4 are the comparison baselines clearly identified; QA5 are quantitative results reported; QA6 are limitations acknowledged.
- In the workbook, blue font marks typed input (values from the authors' search logs) and black font marks formulas.

**Columns of `S1_Coding`.**

| Column | Meaning |
|---|---|
| `Ref` | Reference number in the manuscript (numbered in order of first citation) |
| `Study`, `Year`, `Title`, `Reference (ACM format)`, `DOI` | Bibliographic data of the included study |
| `Search` | `Round 1` or `Round 2` |
| `Family` | `DRL/MARL`, `Meta-heuristic/hybrid`, `Federated` or `Classical ML/DL` |
| `Algorithm / approach` | The technique as named by the study |
| `Data volume`, `Traffic`, `Used protocol`, `Computational resources`, `Workload` | Yes / Partial / No for each decision-making parameter |
| `Used protocol (broad reading)` | Code for the protocol parameter under the broad reading |
| `Protocols named` | Protocols or standards the study names |
| `Energy role` | `Objective`, `Metric only` or `Not considered` |
| `Real hardware` | Yes / No: real hardware in the evaluation |
| `Simulator / tool`, `Architecture`, `Metrics` | Evaluation platform, system architecture and reported metrics |
| `Headline result as reported by the authors` | Numerical result recorded for the study, as the study reports it (empty when none) |
| `Scope flag` | Reason why the study is borderline for inclusion criterion IC1 (retained); empty otherwise |
| `QA1` … `QA6`, `QA total` | Quality items and their sum |

The CSV files in `data/csv/` hold the values stored in the workbook. To rebuild them: `python scripts/export_csv.py`. Excel opens them correctly if you import them as UTF-8.

## Figures

| File | In the review | Shows |
|---|---|---|
| `figures/Fig1_iot_fog_cloud_architecture.png` | Fig. 1 | The three-layer IoT–fog–cloud architecture |
| `figures/Fig2_prisma_flow_diagram.png` | Fig. 2 | PRISMA 2020 flow of the study selection, Rounds 1 and 2 |
| `figures/Fig3_studies_by_year_and_family.png` | Fig. 3 | Number of studies by publication year and algorithmic family |
| `figures/Fig4_parameter_coverage.png` | Fig. 4 | Coverage of the five decision-making parameters in the 93 studies |

## Citation

Please cite the paper (details to be added after publication) and, if you reuse the data, this repository. `CITATION.cff` holds the repository metadata; GitHub shows a "Cite this repository" button from it.

First author's ORCID: <https://orcid.org/0009-0001-9478-3901>. The corresponding author's contact details are given in the paper.

## License

No license has been chosen yet. Until the authors add a `LICENSE` file, the default copyright rules apply and others may not reuse the data or code. Choose the license before the repository is made public.

## Integrity

`SHA256SUMS` lists the SHA-256 hash of every file. `python scripts/manifest.py --check` verifies them on any operating system; on Linux and macOS `sha256sum -c SHA256SUMS` (or `shasum -a 256 -c SHA256SUMS`) does the same. After a deliberate change, `python scripts/manifest.py --write` rewrites the list.
