# Fantasy Football Age Curves

## Background

I have been playing fantasy football for a long time. Recently, I got into playing a certain style of fantasy football called Dynasty. In Dynasty fantasy football, player age is important because you retain your same team from season to season and have the opportunity to trade older players for rookie draft picks. 

I've always been curious to see what the historical NFL data has to say about what age players begin to decline. Based on experience, I have found that running backs typically have shorter careers than other skill positions. The goal of this analysis is to determine if that claim is backed up by the data.

## Question

Do running backs fall off in fantasy production earlier than wide receivers and other skill positions? The analysis compares the age when PPR fantasy points per game falls to 75% of a player's career peak (a 25% decline) and stays at or below that level for the rest of the seasons we observe.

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

## Important Filtering

Before the tests, a player-position is included only if the player ranked top 10 for QB or top 25 for RB, WR, or TE in season PPR points in at least one completed season. The narrower QB cutoff avoids counting too many quarterbacks as fantasy-relevant. 

My definition of 'Falloff' requires one later-observed season and identifies the first season where PPR points per game is at or below 75% of the player's peak and all later observed seasons remain at or below that threshold.

## Main findings

In this filtering and falloff rule:

- Falloff sample sizes: QB 40, RB 144, WR 139, and TE 108 (431 total).
- RB observed mean falloff age: about 27.46 years.
- WR observed mean falloff age: about 29.27 years.
- Observed mean difference (RB - WR): about -1.81 years.
- Two-sided permutation p-value: about 0.0001 using 10,000 permutation draws.
- Median falloff ages: QB 32, RB 27, WR 29, and TE 29 years.
- The RB-minus-WR median bootstrap 95% interval is about -3.0 to 0.0 years.

The full permutation and bootstrap details are in the notebook.

## BS Audit

1. **Question the source.** nflverse and nflfastR produce the season summaries, and the players table supplies birth dates. These sources are supposedly based on NFL tracking and official records. However, you are trusting the dataset creators that are updating these data sources to GitHub when using it. For this reason, there is no guarantee in data quality and accuracy.

2. **Check comparisons.** The top 10 QB and top 25 RB/WR/TE filters are applied separately within each position season, and falloff is calculated separately for each player-position pair. The 25% decline threshold is still a subjective choice: a player at 74% of peak PPG qualifies, while one at 76% does not. Results may differ under other thresholds, so this choice should be treated as a limitation.

3. **Interrogate the result.** The result is not suspiciously convenient. It is a visible difference of about two years. It could still be an artifact of the top-25 ranking and the filtered sample. It would be interesting to see how the results of the permutation tests and bootstrap would turn out if the entire population of players was used. The biggest gap in this analysis is the fact that a player may have a season where they average an unusually large amount of fantasy points in comparison to both their previous and later seasons. In that case, a player may appear to fall off even though they really just had one single outlier season. The other possibility is that the player never had a season with an average PPG that fell below the 25% threshold.

4. **Sanity-check magnitude.** The observed RB-minus-WR mean difference is about -1.81 years; the medians are 27 for RB and 29 for WR. These are differences on the scale of a few NFL seasons, not an implausibly sudden effect.

5. **Name confirmation bias.** I expected RBs to decline earlier because of my own experence in playing fantasy football. I've noticed that running backs usually will either have lower production at a younger age of retire earlier. That expectation could have made me favor a 25% threshold or durable-decline rule. I kept the method fixed across positions and did not compare many threshold choices. A result with no clear RB advantage would weaken the expected conclusion.
