# IMDB Top 5000 Movies — Exploratory Data Analysis

![Python](https://img.shields.io/badge/Python-3.14-blue)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-brightgreen)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange)
![Status](https://img.shields.io/badge/Status-Complete-success)

## Overview

This project analyzes 5,000 top-rated movies from the IMDB database to 
uncover patterns in genre performance, director consistency, audience 
ratings, and how the film industry has shifted over time. The goal was 
to move beyond surface-level rankings and identify what actually drives 
a film's success — insights that would be directly useful to streaming 
platforms, studios, or anyone making data-driven content decisions.

Built entirely in Python using a Jupyter Notebook.

---

## Business Questions

1. What does the distribution of IMDB ratings look like across top films?
2. Which genres consistently produce the highest rated movies?
3. Which directors deliver the most reliable track records of success?
4. How have movie ratings and production volume changed over time?
5. Is there a measurable relationship between runtime and audience rating?

---

## Key Findings

**Ratings cluster tightly between 7.0 and 8.0**
The vast majority of films in this dataset sit in a narrow band — 
nothing below 6.5 makes the top 5000. This suggests IMDB's top list 
is less a spectrum and more a quality threshold, useful for any 
platform building a "critically safe" content library.

**Documentary outperforms every other genre; Horror underperforms**
Documentary holds the highest average genre rating while Horror sits 
at the bottom — indicating that niche, engaged audiences rate more 
generously than broad mainstream viewers. A streaming platform could 
use this to justify investing in documentary content for rating 
credibility while managing expectations on Horror ROI.

**Christopher Nolan maintains an 8.0+ average across 12 films**
Very few directors sustain that consistency at scale. This kind of 
director-level reliability metric could help studios and investors 
evaluate greenlight decisions beyond box office projections alone.

**Older films rate disproportionately higher**
Films from earlier decades score higher on average — likely due to 
survivorship bias, where only the strongest titles from older eras 
remain in circulation and memory. This is an important data quality 
consideration for anyone using IMDB ratings as a raw performance metric.

**Popularity and critical rating are almost perfectly correlated**
The data shows that the most-voted films and the highest-rated films 
are largely the same movies — suggesting that on IMDB, audience 
engagement and quality perception are deeply linked, not in tension.

[INSERT SCREENSHOT — ratings distribution chart]

[INSERT SCREENSHOT — genre average ratings bar chart]

[INSERT SCREENSHOT — ratings over time line chart]

---

## Conclusions & Business Implications

This analysis reveals that IMDB's top 5000 is less a diverse ranking 
and more a filtered view of consensus-approved content. For a streaming 
platform or studio, the most actionable takeaway is that genre and 
director track record are stronger predictors of sustained rating 
performance than production volume or recency. Documentaries represent 
an underutilized high-rating category, and director consistency metrics 
offer a more reliable signal than single-film performance when evaluating 
content investment decisions.

---

## Tools Used

- Python 3.14
- Pandas
- Matplotlib
- Seaborn
- Plotly
- Jupyter Notebook

---

## Dataset

[IMDB Top 5000 Movies — Kaggle](https://www.kaggle.com/datasets/carolzhangdc/imdb-5000-movie-dataset)

---

## How to Run

1. Clone this repository
2. Install requirements: `pip install -r requirements.txt`
3. Open `notebooks/imdb_movies_eda.ipynb` in VS Code
4. Click Run All

---

## Author

**Reuben Cervantes**
[LinkedIn](https://www.linkedin.com/in/reubencervantes-96090a2a8) | 
[GitHub](https://github.com/reubencervantes-svg)
