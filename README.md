# NC DMV Appointment Availability Analysis

This repository explores **when NC DMV appointments become available** by analyzing  
snapshot data over time. The goal is to help people identify **the most efficient**  
**windows to check** for appointments, especially when they can only refresh for a  
short period each day.

## Why this analysis

NC DMV appointment availability can be unpredictable. By studying historical  
release patterns, we can estimate:

*   the **most likely time windows** when new slots appear
*   how **concentrated** availability is within short time windows
*   which windows deliver the **best payoff** for limited checking time

## How the data is gathered

The data represents **periodic snapshots of appointment availability** captured  
from the NC DMV appointment system. Each snapshot records which appointment dates  
were visible at a given time. These snapshots are stored in a database and then  
exported to pickle files for analysis.

The combined dataset used by the notebook lives in:

*   `exports/pickle/combined_availability.pkl`

> Note: The snapshot cadence can vary by source (e.g., ~5‑minute vs ~30‑minute  
> intervals), so the analysis focuses on _first‑seen_ events rather than raw  
> snapshot counts.

## How to use

Open and run:

*   `location_distribution_analysis.ipynb`

This notebook contains:

*   appointment‑type level distribution analysis
*   per‑weekday best 10‑minute windows
*   time‑budget curves showing diminishing returns for longer refresh windows

## TL;DR (first result)

Based on the current dataset, most appointment types concentrate in a very small  
early‑morning window on Mondays and Tuesdays. The table below shows, **for each**  
**appointment type and weekday**, the **single best 10‑minute window** and the  
percentage of that weekday’s first‑seen events captured by that window.

> Note: This is based on a short time span; some weekdays have very few events.  
> High percentages on weekends can be caused by small sample sizes.

| appointment\_type | Monday | Tuesday | Wednesday | Thursday | Friday | Saturday | Sunday |
| --- | --- | --- | --- | --- | --- | --- | --- |
| driver license - first time | 05:50 (88.1%) | 05:00 (89.1%) | 05:10 (59.5%) | NaN | NaN | 21:40 (100.0%) | 17:00 (66.7%) |
| driver license duplicate | 05:50 (90.4%) | 05:40 (90.5%) | 05:10 (82.1%) | NaN | NaN | 21:40 (100.0%) | 14:20 (100.0%) |
| driver license renewal | 06:00 (87.9%) | 06:00 (86.4%) | 05:00 (62.2%) | NaN | NaN | 21:40 (100.0%) | 17:00 (100.0%) |
| fees | 05:00 (92.2%) | 06:00 (91.6%) | 05:10 (84.6%) | NaN | NaN | 21:40 (100.0%) | 17:00 (66.7%) |
| id card | 05:20 (89.4%) | 06:00 (91.6%) | 05:10 (84.2%) | NaN | NaN | 15:20 (50.0%) | 02:20 (50.0%) |
| knowledge/computer test | 05:00 (90.3%) | 06:00 (90.5%) | 05:10 (84.2%) | NaN | NaN | 14:50 (50.0%) | 17:00 (100.0%) |
| legal presence | 05:10 (88.6%) | 06:10 (92.7%) | 05:10 (86.5%) | NaN | NaN | 21:40 (100.0%) | 17:00 (66.7%) |
| motorcycle skills test | 05:30 (33.3%) | 06:10 (93.7%) | 05:20 (100.0%) | NaN | NaN | NaN | NaN |
| non-cdl road test | 05:30 (90.0%) | 06:10 (88.0%) | 05:20 (85.7%) | NaN | NaN | 14:30 (100.0%) | 17:00 (66.7%) |
| permits | 05:30 (91.8%) | 07:00 (92.1%) | 05:20 (78.9%) | NaN | NaN | 21:40 (100.0%) | 14:20 (50.0%) |
| teen driver level 1 | 05:40 (90.8%) | 07:00 (90.9%) | 05:30 (78.9%) | NaN | NaN | 21:40 (100.0%) | 14:20 (50.0%) |
| teen driver level 2 | 05:40 (92.6%) | 07:00 (93.1%) | 05:00 (84.6%) | NaN | NaN | 14:30 (50.0%) | 13:50 (25.0%) |
| teen driver level 3 | 05:10 (92.2%) | 07:00 (95.8%) | 05:20 (81.6%) | NaN | NaN | 14:30 (50.0%) | 13:50 (100.0%) |

## Large files (Git LFS)

Pickle files are tracked with **Git LFS** to avoid bloating the repository.  
If you clone this repo, make sure Git LFS is installed and run:

```
git lfs install
```