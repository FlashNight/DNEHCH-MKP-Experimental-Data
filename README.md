# DNEHCH: instance-level results for the multiple knapsack problem

This repository contains the instance-level experimental results used in the
DNEHCH study of the multiple knapsack problem (MKP). It contains one data file:
`instance_level_results_2100.xlsx`.

## Workbook contents

The workbook has one worksheet, `Instance results`. Rows 1 and 2 contain
grouped column headings; rows 3-2102 contain one row per benchmark instance.
The first three columns give the benchmark group, instance ID, and known optimum.
The remaining columns give five measures for each of eight algorithms:
DNEHCH, DisPSO, GTOA, RTEA, T3-TMDDE, FFLA1, I-EHCH, and K-EHCH. The first
six are the main comparison algorithms; I-EHCH and K-EHCH are ablation variants.

For each algorithm, `Best`, `Mean`, `Worst`, and `SD` summarize the final
objective values from 25 independent runs. `Best` is the maximum, `Worst` is
the minimum, and `SD` is the sample standard deviation. `Mean total time (s)`
is the mean wall-clock runtime per run, in seconds. Numerical cells retain
their stored values even where Excel displays rounded decimals.

## Coverage and missing optima

The 2100 rows comprise 180 SMALL instances and 480 instances in each of FK1,
FK2, FK3, and FK4. A known optimum is recorded for 2070 instances. In the
other 30 rows, the `Known optimum` cell is intentionally blank; those rows
are identifiable by filtering that column. A blank cell means the optimum
was not available in the source results, **not** that the instance has no
mathematical optimum. All eight algorithms' summary measures are present for
those 30 rows. Analyses requiring known optima use the 2070-instance subset.

## Scope

This file contains per-instance summaries, not the 25 individual run records,
random seeds, tuning results, convergence traces, or algorithm source code.
Consequently, it does not by itself reproduce the runs or the complete
experimental workflow. The original benchmark instance files are not
redistributed here; their source is identified in the manuscript.
