# Fantasy Football Age Curves

## Question

Do running backs fall off in fantasy production earlier than wide receivers and other skill positions? The analysis compares the age when PPR fantasy points per game falls to 50% of a player's career peak and stays below that level for the rest of the seasons we observe.

The hypothesis is that running backs have earlier falloff ages than wide receivers.

## Files

- [analysis.ipynb](analysis.ipynb) contains a short EDA subset, the falloff calculation, permutation test, bootstrap intervals, figures, and interpretation.
- [eda.ipynb](eda.ipynb) contains the original exploratory analysis.
- [results/falloff_ages.csv](results/falloff_ages.csv) contains the player-position falloff sample.
- [results/permutation_test_summary.csv](results/permutation_test_summary.csv) contains the permutation-test result.
- [results/bootstrap_median_intervals.csv](results/bootstrap_median_intervals.csv) contains position median bootstrap intervals.
- [results/bootstrap_median_difference.csv](results/bootstrap_median_difference.csv) contains the RB-minus-WR median difference interval.

## Data

The analysis uses the nflverse regular-season player-stat files from 2000-2025 and `players.csv` for birth dates and GSIS IDs:

- [nflverse stats_player release](https://github.com/nflverse/nflverse-data/releases/tag/stats_player)
- [nflreadr player-stats documentation](https://nflreadr.nflverse.com/reference/load_player_stats.html)
- [nflreadr players documentation](https://nflreadr.nflverse.com/reference/load_players.html)

Each stats row represents one player in one regular season. The unit for the falloff test is one player-position observation. Age is calculated as decimal age on September 1 of the season. The 2026 file is not used because it is incomplete.

Before the tests, a player-position is included only if the player ranked top 10 for QB or top 25 for RB, WR, or TE in season PPR points in at least one completed season. The narrower QB cutoff avoids counting too many quarterbacks as fantasy-relevant. Falloff requires at least two later-observed seasons and identifies the first season where PPR points per game is at or below 50% of the player's peak and all later observed seasons remain at or below that threshold.

## Main findings

In this filtering and falloff rule:

- RB observed mean falloff age: about 28.68 years.
- WR observed mean falloff age: about 30.69 years.
- Observed mean difference (RB - WR): about -2.02 years.
- Two-sided permutation p-value: about 0.0001 using 10,000 permutation draws.
- Median falloff ages: QB 32, RB 29, WR 31, and TE 30 years.
- The RB-minus-WR median bootstrap 95% interval is about -3.0 to 0.0 years.

The full permutation and bootstrap details are in the notebook.

## BS Audit

1. **Question the source.** nflverse and nflfastR produce the season summaries, and the players table supplies birth dates. These sources are supposedly based on NFL tracking and official records. However, you are trusting the dataset creators that are updating these data sources to GitHub when using it. For this reason, there is no guarantee in data quality and accuracy.

2. **Check comparisons.** The top 10 QB and top 25 RB/WR/TE filters are applied separately within each position season, and falloff is calculated separately for each player position pair. In terms of comparing the season to season change for the falloff metric threshold of 50%, there are some assumptions made. 50% is a very arbitrary number. What is the players production declined by 49% compared to their peak PPG? That wouldn't be much different from 50% - But the player still ends up getting at least one more season in before their falloff season.

3. **Interrogate the result.** The result is not suspiciously convenient. It is a visible difference of about two years. It could still be an artifact of the top-25 ranking and the career-shape sample, so the test and bootstrap are shown with the complete rule rather than hidden behind a final claim.

4. **Sanity-check magnitude.** A roughly two-year mean difference is small enough to be plausible for a career decline measured over whole seasons. RB median falloff is 29 and WR median is 31, which matches the scale of a few NFL seasons rather than an impossible sudden effect.

5. **Name confirmation bias.** I expected RBs to decline earlier because of my own experence in playing fantasy football. I've noticed that running backs usually will either have lower production at a younger age of retire earlier. That expectation could have made me favor a 50% threshold or durable-decline rule. I kept the method fixed across positions and did not compare many threshold choices. A result with no clear RB advantage would weaken the expected conclusion.
