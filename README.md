# What Turns an Anime Into a Hit? A Data Science Study of 12,000 Titles

An end to end data science project that digs into what actually drives anime ratings, and whether anime fall into a few recognisable "archetypes" you can find through clustering. The work runs from raw data cleaning all the way through statistical testing, regression, and unsupervised learning, and the findings were written up as a published Medium article.

> CS 334: Data Science course project · Spring 2026

## Research question

> What structural attributes significantly influence anime ratings, and can we identify meaningful anime archetypes through clustering?

## What the analysis covers

The notebook works through the full pipeline in order, so it reads as a complete story rather than a pile of plots:

- **Data cleaning and preparation** on a dataset of about 12,000 anime titles, including parsing the messy `episodes` and multi value `genre` columns and handling missing values.
- **Exploratory analysis** of rating distributions, ratings by anime type, average rating by genre, the relationship between episode count and rating, and popularity (member count) versus rating.
- **Agreement analysis** between different score sources, and a look at per user rating variance.
- **A "hidden gems" pass** to surface highly rated but low popularity titles.
- **Hypothesis testing** with t-tests, including whether TV series and movies differ significantly in rating, plus pairwise comparisons across types.
- **Linear regression** to predict anime rating, with engineered features, coefficient interpretation, statistical significance of each coefficient, an actual versus predicted comparison, and residual analysis.
- **K-Means clustering** to discover anime archetypes, with the elbow method used to validate K = 4, cluster visualisation, archetype profiles, and the genre makeup of each cluster.
- **A summary of key findings** pulling the statistical, regression, and clustering results together.

## Tech stack

Python · pandas · NumPy · scikit-learn · SciPy · matplotlib and seaborn · Jupyter

## Repository contents

| File | Description |
|------|-------------|
| `Group10_Checkpoint4.ipynb` | The full analysis notebook, cleaning through clustering |
| `blog_post.txt` | The written write up, including the link to the published Medium article |

## Read the write up

A reader friendly summary of the findings is published on Medium. The link is in `blog_post.txt`.

> Note: the project's presentation video was left out of this repo to keep it lightweight. Host it on Drive or YouTube and link it here if you want it included.

## Authors

Group 10, LUMS Data Science. Maintained by [Muhammad Yahya Rahim](https://github.com/27100218).
