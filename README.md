# Physical Activity, Diabetes, and HbA1c in NHANES 2013–2014

**Team members:** Carlos Campos Lozano, Sarina Russ, and Alejandro Pedraza

## Problem statement

How do HbA1c levels vary among adults with low, moderate, or high physical activity? We want to see whether that pattern differs by age or between adults with and without diagnosed diabetes.

For Task 2, we started with the demographics and lab data. We created one RDD with participants’ ages and another with their HbA1c results, then joined them by participant ID (`SEQN`). We found 5,690 adults aged 18 or older with a recorded HbA1c result.

## Data sources and description

All four datasets come from the 2013–2014 National Health and Nutrition Examination Survey (NHANES).

| Dataset | What it contains | How we use it |
| --- | --- | --- |
| [Demographics (DEMO_H)](https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2013/DataFiles/DEMO_H.htm) | One record per participant, including age | Select adults aged 18 or older for Task 2 |
| [Glycohemoglobin (GHB_H)](https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2013/DataFiles/GHB_H.htm) | Participants’ measured HbA1c levels | Match each adult to their lab result for Task 2 |
| [Physical activity (PAXMIN_H)](https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2013/DataFiles/PAXMIN_H.htm) | Minute-by-minute movement measurements | Later, we’ll summarize activity for each participant before joining it to the lab data |
| [Diabetes questionnaire (DIQ_H)](https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2013/DataFiles/DIQ_H.htm) | Survey responses about diabetes | Later, we’ll use reported diagnoses to group participants |

## Task 2 schema

The joined output has one row per adult with both an age and an HbA1c result. Spark writes these columns in the following order, separated by tabs, with no header.

| Column | Type | Meaning |
| --- | --- | --- |
| `SEQN` | Integer | Participant ID used to join the two RDDs |
| `RIDAGEYR` | Integer | Age in years (80 means 80 or older) |
| `LBXGH` | Float | Measured HbA1c (%) |

## Repository structure and run order

- `01_create_nhanes_rdds.ipynb` is the only notebook for Task 2. It reads `DEMO_H.xpt.txt` and `GHB_H.xpt.txt` from the bucket’s `raw/` folder, creates the two RDDs, joins them, and writes the results with `saveAsTextFile()`.
- `requirements.txt` lists pandas, which we use to read the two SAS transport files. Spark comes with the course cluster.

Open the notebook in the Databricks Git folder, attach the course cluster that supports RDDs, and run the cells from top to bottom. The first cell reads the GCP credentials from the workspace secret scope `gcp_scope`.

Each run writes three folders under `gs://pa-diabetes-hba1c-nhanes-2013-2014/processed/<run_id>/`: `demographics/` (ID and age), `hba1c/` (ID and HbA1c), and `joined/` (all three columns). The last cell prints the output path and reads back three joined records so we can check what was saved.
