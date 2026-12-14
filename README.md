# What wins Survivor? Strategy, strength or social play

An R analysis of every season of the U.S. version of *Survivor*. I built my own **strategic**, **physical** and **social** scores for each player from votes, idols and advantages, challenge results and alliances, then tested which one best predicts how far a player gets and whether they win.

**[Read the full report →](survivor_analysis.md)** (all code, 15 visualizations, regression and bootstrap results)

## Question

Which part of Survivor's core gameplay (strategic, physical or social) contributes most to a player's success, measured by how close they get to the final tribal council and whether they win?

## What I found

- Winners have a substantially higher **strategic score** than non-winners, and **voting accuracy** is the strategic component most tied to success.
- **Physical dominance is negatively related to success.** Being seen as a physical threat may hurt a player's chances of winning.

## How I did it

1. **Data:** the [survivoR](https://github.com/doehm/survivoR) package: contestants, vote history, advantage movement and challenge results.
2. **Scores:** one score per gameplay style, built from metrics such as voting accuracy and advantage success (strategic), individual immunity wins and challenge consistency (physical), and alliance and social measures (social).
3. **Visualizations:** five chart types per style, 15 in total: change across seasons, winners vs. non-winners, components by placement group, score distributions among finalists, and win probability by score level.
4. **Statistics:** linear regression on a normalized placement score (1 = winner, 0 = first out), standardized coefficients to compare predictors on different scales, bootstrap confidence intervals for the difference between coefficients, and a full model with all three styles.

**Tools:** R, tidyverse (dplyr, tidyr, ggplot2), R Markdown, knitr

## Run it yourself

```r
install.packages(c("tidyverse", "rmarkdown", "survivoR"))
rmarkdown::render("survivor_analysis.Rmd")
```

This renders `survivor_analysis.md` and its figures. I wrote the analysis in May 2025. The report here was re-rendered in December 2026 with the latest survivoR data, so counts may differ slightly from the original.

## Files

| File | What it is |
|---|---|
| `survivor_analysis.Rmd` | The analysis: text, code and references |
| `survivor_analysis.md` | The rendered report, viewable on GitHub |
| `survivor_analysis_files/` | The report's figures |

## Author

**Mirla Irías Carbajal**, M.S. Data Science student at Rice University · [Portfolio](https://mianiela22.github.io/mirla-s-portafolio/) · [LinkedIn](https://www.linkedin.com/in/mirla-irias-carbajal-917168295/)
