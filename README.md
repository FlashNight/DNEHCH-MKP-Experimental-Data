# DNEHCH for the MKP: Supplementary Experimental Results

This repository provides supplementary experimental results for the manuscript *DNEHCH: A Dual-Network Evolutionary Hyper-Construction Heuristic for the Multiple Knapsack Problem*. The results are provided in [MKP_2100_Instance_Results.xlsx](MKP_2100_Instance_Results.xlsx).

## Dataset Overview

The dataset contains results for 2,100 MKP benchmark instances: 180 SMALL instances and 480 instances in each of the four groups FK1, FK2, FK3, and FK4.

Results are provided for DNEHCH, five comparison algorithms (DisPSO, GTOA, RTEA, T3-TMDDE, and FFLA1), and two ablation variants (I-EHCH and K-EHCH). Each algorithm was evaluated on every benchmark instance over 25 independent runs.

## Data Structure and Column Definitions

| Column | Description |
| :--- | :--- |
| `Group` | Benchmark group to which the instance belongs. |
| `Instance ID` | Identifier of the benchmark instance. |
| `Opt` | Known optimal objective value. |
| `Best` | Maximum final objective value. |
| `Mean` | Mean final objective value. |
| `Worst` | Minimum final objective value. |
| `SD` | Standard deviation of final objective values. |
| `Mean runtime (s)` | Mean runtime, measured in seconds. |

**Note on reference optima.** Reference optimal objective values are available for 2,070 of the 2,100 benchmark instances. The corresponding detailed records are available on [Jean-François Côté's webpage](https://sites.google.com/view/jfcote/). The `Opt` field is blank for the remaining 30 instances because no certified optimal objective values are available. These instances are excluded from the main comparison, but their algorithmic results are retained in the dataset.
