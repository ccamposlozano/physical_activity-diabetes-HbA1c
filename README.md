# Physical activity, diabetes and HbA1c

Carlos Campos Lozano, Sarina Russ and Alejandro Pedraza

We used NHANES 2013–2014 data to see how average HbA1c varies across low, moderate and high activity groups. We also looked at whether the pattern changes with age or a reported diabetes diagnosis.

## Running Task 3 in Databricks

**Start with 03 if you're using the saved data.** Then run 04 through 07 for the four questions from Task 1. Each notebook reads the same RDD from GCS, so you can also run any of the four EDA notebooks on its own.

Use the team's Git folder on `main` and attach the notebooks to `physical_activity-diabetes-HbA1c Cluster 3`. We installed pandas and matplotlib from [requirements.txt](requirements.txt) under **Compute → Libraries**. The notebooks use Databricks secrets in `gcp_scope` to read from our private bucket.

| Notebook | What we did |
| --- | --- |
| [01_create_nhanes_rdds.ipynb](01_create_nhanes_rdds.ipynb) | Joined age and HbA1c by participant ID (`SEQN`) for adults 18 and older in Task 2. |
| [02_preprocessing_combined.ipynb](02_preprocessing_combined.ipynb) | Added diabetes status, averaged movement over valid minutes for each person and saved the activity and age groups. |
| [03_check_analysis.ipynb](03_check_analysis.ipynb) | Checked for duplicate IDs, counted adults in each group and checked how many had fewer than 600 valid minutes. |
| [04_eda_without_diabetes.ipynb](04_eda_without_diabetes.ipynb) | Q1. Compared mean HbA1c across activity groups for adults who reported no diabetes diagnosis. |
| [05_eda_with_diabetes.ipynb](05_eda_with_diabetes.ipynb) | Q2. Made the same bar chart for adults who reported a diabetes diagnosis. |
| [06_eda_compare_diabetes_groups.ipynb](06_eda_compare_diabetes_groups.ipynb) | Q3. Plotted both groups on one graph to compare the two trends. |
| [07_eda_age_groups.ipynb](07_eda_age_groups.ipynb) | Q4. Repeated the comparison for ages 18–39, 40–59 and 60+. |

The saved data came from `02_preprocessing_combined.ipynb`. Skip `02_preprocessing.ipynb`, our earlier version.

## Data

We started with 5,690 adults who had an HbA1c result. After matching the questionnaire and activity records, we had 4,807 adults. We split the full sample into thirds by average movement per valid minute and used the same cutoffs for every comparison. The averages are unweighted.

Our four NHANES files were [Demographics (DEMO_H)](https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2013/DataFiles/DEMO_H.htm), [Glycohemoglobin (GHB_H)](https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2013/DataFiles/GHB_H.htm), [Physical activity (PAXMIN_H)](https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2013/DataFiles/PAXMIN_H.htm) and [Diabetes questionnaire (DIQ_H)](https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2013/DataFiles/DIQ_H.htm).

| GCS folder | Location |
| --- | --- |
| Raw files | `gs://pa-diabetes-hba1c-nhanes-2013-2014/raw/` |
| Task 2 output used by 02 | `gs://pa-diabetes-hba1c-nhanes-2013-2014/processed/20261129T191416768358Z/joined/` |
| Task 3 input for 03–07 | `gs://pa-diabetes-hba1c-nhanes-2013-2014/processed/20261214T031154068173Z/analysis/` |
| Activity cutoffs | `gs://pa-diabetes-hba1c-nhanes-2013-2014/processed/20261214T031154068173Z/activity_thresholds/` |

The Task 2 rows contain `SEQN`, `RIDAGEYR` (age) and `LBXGH` (HbA1c). The Task 3 files have one tab-separated row per adult, with no header. The columns are participant ID, age, HbA1c, reported diabetes status, average activity, valid minutes, activity group and age group, in that order.

## Rebuilding the data

1. Run 01 and copy the run ID it prints into `previous_output` in 02. Skip this step to reuse the saved Task 2 RDD.
2. Run `02_preprocessing_combined.ipynb`. Cell 7 converts the large activity file to `raw/tsv/PAXMIN_H.tsv`. If that file is already up to date, skip cell 7.
3. Copy the new output path printed by 02 and append `/analysis`. Update `path` and the input description in 03–07 before running them again.

## Spark efficiency

We broadcast the eligible IDs in 02 and summarized the minute records before joining them to the lab data. In 03 we cached the rows for repeated checks. In 04–07 we used `reduceByKey` to add up HbA1c values and counts within partitions before the shuffle. We collected just 3, 3, 6 and 18 group summaries, respectively, for the plots.
