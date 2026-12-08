# Benchmark Results for the Multiple Knapsack Problem

Instance-level experimental summaries for the DNEHCH study of the multiple
knapsack problem (MKP).

## At a glance

| Dataset | Summary |
| --- | --- |
| Data file | [MKP_2100_Instance_Results.xlsx](MKP_2100_Instance_Results.xlsx) |
| Instances | 2,100: SMALL (180) and FK1-FK4 (480 each) |
| Algorithms | DNEHCH; five comparison methods (DisPSO, GTOA, RTEA, T3-TMDDE, FFLA1); and two ablation variants (I-EHCH, K-EHCH) |
| Runs | 25 independent runs per algorithm and instance |
| Known optima | 2,070 available; 30 unavailable |

## Reading the workbook

The `Instance results` sheet has two header rows and one data row per instance.

| Columns | Meaning |
| --- | --- |
| `Group`, `Instance ID` | Benchmark set and instance identifier |
| `Opt` | Known optimum, if available |
| `Best`, `Mean`, `Worst`, `SD` | Final objective-value statistics across 25 runs for each algorithm. `Best` is the maximum, `Worst` the minimum, and `SD` the sample standard deviation. |
| `Mean runtime (s)` | Mean wall-clock runtime per run, in seconds |

The 30 blank `Opt` cells mean that reference optima were unavailable, not that
those instances lack mathematical optima. Analyses requiring known optima use
the other 2,070 instances.
