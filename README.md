# Exploring and Visualizing The Gender Gap

A small Python project where I look at the percentage of bachelor's degrees earned by women in the USA, from 1970 to 2011, using pandas and line charts.

## Data
Dataset: "BachelorsDegreeWomenUSA" on Kaggle, by SureshSrinivas
https://www.kaggle.com/datasets/sureshsrinivas/bachelorsdegreewomenusa

File: `percent-bachelors-degrees-women-usa.csv`. It is also in this repository, so you can download it from here.

Each column is a subject (17 subjects), and each value is the percentage of bachelor's degrees earned by women in that year.

Credit: The dataset was shared on Kaggle by SureshSrinivas. The Kaggle page says the data is released by the Department of Education Statistics, and Randal Olson made it available on his personal website.

License: The data is under the CC0 Public Domain license. My code is under Apache 2.0.

## Questions I answered
1. Which years are in the data?
2. How did the share of women in Biology change over the years?
3. How do women and men compare in Computer Science?
4. How do Biology, Computer Science, Engineering and Education compare?
5. What changed between 1970 and 2011?

## Results

**Years in the data**
| | Year |
|---|---|
| First year | 1970 |
| Last year | 2011 |

**1970 vs 2011 (percentage of degrees earned by women)**
| Year | Biology | Computer Science | Engineering | Education |
|---|---|---|---|---|
| 1970 | 29.088363 | 13.6 | 0.8 | 74.535328 |
| 2011 | 58.742397 | 18.2 | 17.5 | 79.432812 |

## Charts

**Women in Biology (%)**

![Women in Biology](images/01_women_in_biology.png)

**Computer Science: women and men (%)**

![Computer Science](images/02_computer_science.png)

**Women in four subjects (%)**

![Four subjects](images/03_four_subjects.png)

## What I learned
- Find the first and last value with `min` and `max`
- Make a line chart with `plot`
- Draw two lines on one chart with `plt.plot` and `plt.legend`
- Find the men's percentage as 100 minus the women's percentage
- Pick rows for some years with `isin`

## How to run
1. Download `percent-bachelors-degrees-women-usa.csv` from this repository or from the Kaggle link above.
2. Open `Gender_Gap.ipynb` in Google Colab.
3. Upload the CSV file in the Files panel.
4. Click **Runtime > Run all**.

## Tools
Python, pandas, matplotlib, Google Colab
