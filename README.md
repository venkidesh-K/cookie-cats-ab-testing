# Cookie Cats A/B test: gate at level 30 vs level 40

Does moving the gate from level 30 to level 40 keep more players, or fewer?

Cookie Cats is a mobile puzzle game. At a certain level a gate stops the player until they wait or pay, so where that gate sits can change how long people stay. The company tested it by moving the gate from level 30 to level 40, and new players were split at random between the two versions.

I did this as a learning project in Python (Jupyter, pandas, scipy, matplotlib), using the public Cookie Cats data from Kaggle.

## What I did

1. **Loaded the data and checked the two groups:** 90,189 players, 44,700 in `gate_30` and 45,489 in `gate_40`. Almost equal, which is what a fair test needs.
2. **Worked out the return rate** after 1 day and after 7 days for each group.
3. **Ran a chi-square test** on both return rates, to check whether the gap is real or could be luck.
4. **Drew a bar chart** of the two return rates side by side.
5. **Compared rounds played per player** using the median and a Mann-Whitney U test, because a few players played tens of thousands of rounds and pull the average up.
6. **Measured the size of the day-7 drop** with a 95% confidence interval.

## The rules

- **Return rate:** the share of players in a group who came back after 1 day or 7 days (`retention_1`, `retention_7` in the data).
- **p-value:** the chance of seeing a gap this big if the two versions were really the same. Below 0.05 the gap is treated as real. Above 0.05 it could be luck, so we cannot say one version is better.
- **95% confidence interval:** the range the true gap probably sits in. If the whole range is on one side of zero, the gap is real.

## Results

| Measure | gate_30 | gate_40 | Test | p-value |
| --- | --- | --- | --- | --- |
| Day-1 return | 44.82% | 44.23% | chi-square | 0.0755 |
| Day-7 return | 19.02% | 18.20% | chi-square | 0.0016 |
| Rounds played (median) | 17 | 16 | Mann-Whitney U | 0.0502 |

- **Day 1:** p = 0.0755, above 0.05, so the small gap could be luck.
- **Day 7:** p = 0.0016, far below 0.05, so `gate_40` really does bring fewer players back.
- **Rounds:** median 17 against 16, p = 0.0502, right on the line, so rounds cannot be called clearly different. The averages (52.5 against 51.3) are misleading here: one `gate_30` player played 49,854 rounds, while the highest in `gate_40` was 2,640.
- **Size of the day-7 drop:** -0.82 points (gate_40 minus gate_30), 95% CI -1.33 to -0.31. The whole range is below zero.

![Retention by gate version](retention_by_gate.png)

## What I would tell the product team

Keep the gate at level 30. Moving it to 40 lowered week-1 retention by about 0.8 points, and rounds played did not improve enough to make up for it.

Because players were put into the two versions at random, the difference can be put down to the gate position itself. That is what makes an A/B test stronger than comparing two groups of players who were already there.

## Repository contents

| Path | What it is |
| --- | --- |
| `01_ab_test_analysis.ipynb` | The full analysis: loading and group check, return rates, chi-square test, chart, rounds, confidence interval |
| `retention_by_gate.png` | Bar chart of day-1 and day-7 return rates for both gates |

## Limits

- The drop is small. With about 45,000 players per group, this test could reliably catch a difference of about 0.7 points or more in day-7 retention; a smaller real difference would have gone unnoticed.
- Rounds played is heavily skewed, so I compared medians. A test on averages would be pushed around by a handful of very heavy players.
- This shows the gate position changed retention, not why. Level difficulty, the wait-or-pay step and what happens right after the gate are all possible reasons.
- The data is one test from one period, so it does not describe how the game performs today.

## Data

The data is not included in this repository. Download `cookie_cats.csv` from Kaggle and put it next to the notebook: https://www.kaggle.com/datasets/mursideyarkin/mobile-games-ab-testing-cookie-cats
