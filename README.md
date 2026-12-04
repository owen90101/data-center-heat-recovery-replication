# Contract-constrained investment and minimum public support for data-center heat recovery

This repository contains the replication package for Revision 1 of the manuscript submitted to the *Journal of Cleaner Production*. The financial cases are constructed to study the effects of contractual payment limits and public support.

## Download and contents

[Download the complete research code and data](./8_Supplementary_Code_and_Data.zip?raw=true). Extract the ZIP before running the scripts. The archive contains 82 files, including the following.

| Location in the ZIP | Contents |
| --- | --- |
| `model/waste-heat-policy-writing_20261017/` | Constructed inputs, the participation and budget models, baseline results, and source data for the hourly check |
| `model/registered_design/` | Registered design, dispatch-grid and continuous linear-programming comparisons, archived outputs, and figure scripts |
| `revision/` | First-revision analysis scripts, 28 result tables, and four figures |
| `README.txt` | Full file inventory, table-to-manuscript crosswalk, prerequisites, and reproduction details |

## Reproduce the first-revision analyses

From the extracted folder containing `requirements.txt`, use the Python version specified in that file and run the following commands.

```text
python -m pip install -r requirements.txt
cd revision
python run_revision_analyses.py
```

The script checks the archived 50 kW grid and continuous linear-programming selections before running the sensitivity analyses, hourly check and emissions accounting. It writes to `revision/regenerated/`. The original plotting workflow for Figures 1–13 has separate prerequisites, including an export helper that is not bundled. See `README.txt` for details.

## Third-party data attribution

The archive includes an unmodified copy of *Helsingin kaukolämmön tuotantotarve* (Helsinki district-heating production requirement) maintained by Helen Oy, retrieved on 7 October 2026. The file `model/waste-heat-policy-writing_20261017/data/helen_hourly_original.csv` is distributed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The hourly sensitivity analysis selects the UTC year 2024 and scales the profile. [Source dataset at Helsinki Region Infoshare](https://hri.fi/data/dataset/helsingin-kaukolammon-tuotantotarve).

SHA-256 of the ZIP: `1814b10c8ebd73430abb5db29eecbf9deeeb4bf5d30cfc61a731ca9334edc779`.

