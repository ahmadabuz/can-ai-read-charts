# Can AI Models Read Charts?

A small experiment on how chart design and prompt wording affect
DeepSeek's reading of charts.

## Data
Movie dataset: https://huggingface.co/datasets/Pablinho/movies-dataset

I used the 1,000 most popular movies, grouped by first-listed genre:
Action, Animation, Horror, Drama and Adventure.

## Method
- Charts made in Power BI
- Model: DeepSeek-V4.1-Flash-1017 in DeepSeek chat
- Tested in December 2026, with Search and DeepThink off
- Each test run 3 times, each in a new chat
- Score: average absolute difference from the true value

All 21 answers are in the [DeepSeek answers](DeepSeek%20answers) folder.

## Part 1: Simple charts

Prompt:

> Rank these genres from largest to smallest. Then estimate each one as
> a percentage of the largest. Base your answer only on the chart.

Error is in percentage points. Action, the largest genre, is excluded
from the score.

| Chart | Error |
|---|---|
| Treemap | 10.1 |
| Column, no value axis | 7.2 |
| Pie | 6.5 |
| Column, with axis and gridlines | 1.4 |

**Treemap**

![Treemap of five movie genres](phase1/treemap.png)

**Pie chart**

![Pie chart of five movie genres](phase1/pie.png)

I chose the column chart to test whether adding a scale would help.

**Before: no value axis**

![Column chart without a value axis](phase1/column_noaxis.png)

**After: axis and gridlines added**

![Column chart with axis and gridlines](phase1/column_axis.png)

## Part 2: Ratings by genre

Movies in each genre are split into three rating groups:
High (7+), Medium (6-6.9) and Low (under 6).

Prompt:

> For each genre, estimate the number of movies in each rating group.
> Base your answer only on the chart. Answer as a table with the
> columns: Genre, High, Low, Medium.

The first stacked test asked for the columns as Low, Medium, High,
which did not match the chart's order.

Error is in number of movies.

| Chart and prompt | Error |
|---|---|
| Stacked, column order differs from chart | 37.4 |
| Stacked, column order matches chart | 1.9 |
| Clustered, column order matches chart | 0.5 |

**Stacked**

![Stacked column chart](phase2/stacked.png)

**Clustered**

![Clustered column chart](phase2/clustered.png)

## Findings
1. Adding a value axis and gridlines reduced the column chart's error
   from 7.2 to 1.4 percentage points.
2. With the stacked chart, DeepSeek often put values in the wrong group
   when the requested column order differed from the chart.
3. The clustered chart was read slightly more accurately than the
   stacked one.

## Limitations
- One model, one dataset, five genres, three runs per test.
- The clustered chart had gridlines every 20 and the stacked chart every
  50, so the difference between them may not come from layout alone.
- Results may change as the model is updated.
