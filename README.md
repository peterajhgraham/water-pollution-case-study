# Do bigger states pollute their water more?

It sounds obvious. More land, more farms, more factories, more waste.

So we took the EPA's water discharge records for every state, matched them with land
area, and fitted a line. This is the story of why that line means nothing, and how
the statistics said so.

![Pounds of pollutants discharged per state, with Missouri far darker than the rest](Tableau_Visuals.png)

One state on that map is not like the others. **Missouri reports 376 billion pounds a
year, 61% of the national total.** Idaho is second with 13%. Texas, more than three
times the size of either, has 2.4%.

## The answer

No, not in this data. The correlation between a state's area and its pollution is
**0.004**. Five measures of land and water area together explain 1.3% of the
differences between states.

## Checking the answer

A model can be wrong in ways its summary table does not show, so we tested the
assumptions behind it too.

| Question | Test | Result | Verdict |
|---|---|---|---|
| Does area predict pollution? | Linear regression | R² = 0.013, p = 0.99 | No |
| Are the errors normally distributed? | Anderson–Darling | p ≈ 10⁻³⁰ | **No, badly** |
| Are the errors independent? | Durbin–Watson | 2.14 (2 is ideal) | Yes |
| Is their spread even? | Breusch–Pagan | p = 0.996 | No sign of a problem |
| Is the overlap between the area columns hiding something? | Regression on SVD components | R² = 0.012, p = 0.75 | No |
| Are a few extreme states hiding something? | Robust regression (Huber) | No area effect | No |

One assumption fails, and the map shows why. With one state that far from the rest,
the usual p-values cannot be trusted. That is why the last two rows matter: two other
routes, same answer.

## What we learned

- **A trend line is not evidence.** The class [white paper](White_Paper.pdf) reads the
  line as real and says bigger states tend to pollute more. The tests do not support
  that. The gap between the two is the lesson.
- **Look at the data before the model.** Almost all of Missouri's total comes from its
  minor permits. A number that large could be a real source or a reporting error, and it
  should be checked before anything is concluded about Missouri.
- **Size is the wrong question.** Industry, population and reporting rules are better
  places to look next.

## In this repository

| File | What it is |
|---|---|
| [`Water_Pollution_Project.ipynb`](Water_Pollution_Project.ipynb) | The full analysis with its results |
| [`State_Statistics_Data.csv`](State_Statistics_Data.csv) | EPA discharge data by state |
| [`Tableau_Visuals.png`](Tableau_Visuals.png) | The map above |
| [`White_Paper.pdf`](White_Paper.pdf) | The original class write-up |

You can read the notebook, with every result, right here on GitHub. To run it, open it
in Google Colab: it was written for Colab and downloads its two data files from Google
Drive. The land area file is not in this repository.

*The data covers the 50 states and Washington, D.C. A semester project with the Brown
University Data Science Institute, spring 2024.*
