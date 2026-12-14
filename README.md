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
| [Physical activity (PAXMIN_H)](https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2013/DataFiles/PAXMIN_H.htm) | Minute-by-minute movement measurements | Summarize activity for each participant before joining it to the lab data |
| [Diabetes questionnaire (DIQ_H)](https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2013/DataFiles/DIQ_H.htm) | Survey responses about diabetes | Use reported diagnoses to group participants |

## Task 2 schema

The joined output has one row per adult with both an age and an HbA1c result. Spark writes these columns in the following order, separated by tabs, with no header.

| Column | Type | Meaning |
| --- | --- | --- |
| `SEQN` | Integer | Participant ID used to join the two RDDs |
| `RIDAGEYR` | Integer | Age in years (80 means 80 or older) |
| `LBXGH` | Float | Measured HbA1c (%) |

## Task 3

We matched the Task 2 data with the diabetes questionnaire and the activity summaries. The saved dataset has one row per adult, with 4,807 distinct participants. The activity groups are thirds of the full sample based on average movement per valid minute. We use the same cutoffs for both diagnosis groups.

### Run the analysis

Use the team's non-serverless cluster in Databricks. Check that pandas and matplotlib are available on the cluster. PySpark comes with Databricks Runtime. The notebooks use the existing `gcp_scope` secrets to access the private bucket. Keep credentials and data outside Git.

To reproduce the charts from the saved data, start at 03 and run each notebook from top to bottom. The analysis notebooks read the same GCS folder independently.

| Notebook | Purpose |
| --- | --- |
| `01_create_nhanes_rdds.ipynb` | Read demographics and lab results, select adults and join by SEQN. |
| `02_preprocessing.ipynb` | Add reported diagnosis, summarize activity per person and save the activity groups. |
| `03_check_analysis.ipynb` | Check unique IDs, counts by group and how many adults have few recorded minutes. |
| `04_eda_without_diabetes.ipynb` | Compare mean HbA1c by activity among adults without a reported diagnosis (Q1). |
| `05_eda_with_diabetes.ipynb` | Repeat the comparison for adults who reported a diagnosis (Q2). |
| `06_eda_compare_diabetes_groups.ipynb` | Compare HbA1c across activity groups by reported diabetes status (Q3). |
| `07_eda_age_groups.ipynb` | Repeat the comparison within age groups 18–39, 40–59 and 60+ (Q4). |

### GCS locations

- Raw files: `gs://pa-diabetes-hba1c-nhanes-2013-2014/raw/`
- Task 2 input for 02: `gs://pa-diabetes-hba1c-nhanes-2013-2014/processed/20261129T191416768358Z/joined/`
- Task 3 analysis: `gs://pa-diabetes-hba1c-nhanes-2013-2014/processed/20261212T184402390024Z/analysis/`
- Activity cutoffs: `gs://pa-diabetes-hba1c-nhanes-2013-2014/processed/20261212T184402390024Z/activity_thresholds/`

To rebuild the data, run 01, update the input run ID in 02 and choose a fresh checkpoint path before running 02. The existing `processed/activity_checkpoint` folder is already populated. Update the analysis paths in the remaining notebooks to match the new output.

### Spark processing

Notebook 03 caches the rows for repeated checks. Notebooks 04 and 05 filter by reported diagnosis and use reduceByKey to combine HbA1c sums and participant counts within partitions before shuffling. Each of those notebooks collects three group summaries. Notebook 06 groups by diagnosis and activity, and 07 adds age group to the key. They collect six and eighteen summaries, respectively, from 4,807 rows. The means are unweighted and describe this sample.
