# Selective look-ahead for Wi-Fi multiperson tracking

Derived data accompanying *Selective Look-Ahead for Post-Gap Data Association in Wi-Fi Multiperson Tracking*.

| Folder | Contents |
|---|---|
| abstrack | Source-domain policy summaries, fold-specific thresholds, clean replay event ledger, margins and revision labels, matched-budget comparisons, random waiting schedules' total errors, and candidate-deletion results. |
| wifi3d | Recovery-level outputs from the official Person-in-WiFi 3D test and two retrospective splits (unique and shared clip prefixes), paired bootstrap intervals, and reference-link sensitivity. |
| radar | Transfer results by mmRadLoc split. The pooled row includes the official test recording. |

## Reading the tables

CSV files use comma separators. Files ending in .gz are gzip-compressed CSV. In the AbsTrack event ledger, use environment, file and recovery frame t to identify an event; in the external Wi-Fi ledgers use clip, segment start and frame. Values of root index the initial assignment in an event. The h column counts future frames read for that recovery; ordered is its release delay in frames. An empty error is an event without sufficient follow-up for scoring. Source policy names and totals appear in source_table.csv. External modes fixed, gate and ratio denote three-frame search, margin gating and likelihood-ratio pruning. The children column counts scored continuations after the initial assignment.

The AbsTrack margin table contains 1,993 recoveries and 47 fixed-search revisions. The gate used 1,133 future-frame reads against 5,765 for fixed search. In the official external Wi-Fi ledger, filtering on mode before counting gives 731 recoveries per policy, including three fixed-search revisions. The gate and pruner matched all 731 fixed decisions, reading 460 and 476 frames respectively. The retrospective splits are additional analyses of the same Wi-Fi release.

## Original measurement sources

- [AbsTrack](https://github.com/zs-zhoushuang/AbsTrack)
- [Person-in-WiFi 3D](https://github.com/aiotgroup/Person-in-WiFi-3D-repo)
- [mmRadLoc](https://zenodo.org/records/17526861)

The source projects distribute the measurements used to compute these results. This repository distributes derived tracking and evaluation data.
