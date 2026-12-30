<p align="center">
  <img src="docs/images/banner.webp" alt="Data Science Labs: eight experiments in Python, from collecting data to clustering it. Behind the title, height plotted against weight with a fitted line." width="100%">
</p>

My notebooks for the Data Science Laboratory course, Semester 3 of B.Tech CSE at RV University. Each folder has the notebook, its data, the figures and a short write-up of what came out.

**Francis Reuben R** · 1RUA25CSE0168 · Section G

## Experiments

| Lab | Topic | What it covers |
|---|---|---|
| **1** | [Data collection](Semester-3/Labs-Semester-3/Lab%2001) | Weather and air quality from the Open-Meteo APIs, and a bookstore scraped page by page |
| **2a** | [Data wrangling](Semester-3/Labs-Semester-3/Exp%202/Exp%202a) | A placement table: missing values, scaling, outliers and encoding |
| **2b** | [Data wrangling](Semester-3/Labs-Semester-3/Exp%202/Exp%202b) | The Automobile table, cleaned and split into inputs and target |
| **3** | [Descriptive statistics](Semester-3/Labs-Semester-3/Lab%2003) | A student survey and a gym membership table, both synthetic |
| **4** | [Hypothesis testing](Semester-3/Labs-Semester-3/Lab%2004) | One-sample Z-tests and t-tests, one-tailed and two-tailed |
| **4b** | [Probability distributions](Semester-3/Labs-Semester-3/Lab%2004b) | Bernoulli, binomial, Poisson, normal and uniform |
| **5** | [Linear regression](Semester-3/Labs-Semester-3/Lab%2005) | Weight from height (R² 0.85) and food delivery time (R² 0.77) |
| **6** | [Logistic regression](Semester-3/Labs-Semester-3/Lab%2006) | Insurance, gender and staff retention, with gradient descent by hand |
| **7** | [K nearest neighbours](Semester-3/Labs-Semester-3/Lab%2007) | Iris species (29 of 30 right) and handwritten digits |
| **8** | [K-means clustering](Semester-3/Labs-Semester-3/Lab%2008) | Income groups and wine, written from scratch and checked against scikit-learn |

| Digits, 8 by 8 pixels | Wine, clustered twice |
|---|---|
| ![Ten sample handwritten digits](Semester-3/Labs-Semester-3/Lab%2007/figures/digits_samples.png) | ![Wine groups: the true labels, K-means from scratch, and scikit-learn](Semester-3/Labs-Semester-3/Lab%2008/figures/wine_pca.png) |

Labs 6 to 8 also build the method by hand before using the library, so you can see that both agree.

## Run a notebook

You need Python 3 and Jupyter.

```bash
git clone https://github.com/francisreubenr-rvu/Data-Science-Labs.git
cd Data-Science-Labs
pip install -r requirements.txt
jupyter notebook
```

Then open any folder under `Semester-3/Labs-Semester-3/`. The data is included, so only Lab 1 needs the internet.

## In each lab folder

```text
Ex.No.N.ipynb               the notebook, already run
1RUA..._LabN.ipynb          the same notebook, named for submission
Record_ExpN_....pdf         the lab record
figures/, flowchart.png     charts and the pipeline
README.md                   the aim, the data and the results
```

Older labs have fewer of these files.

[MIT licence](LICENSE)
