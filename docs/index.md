# finalproject

Final project for **BST260 (Fall 2026)**, by Yixuan Xin.

This R package and website bring together two reproducible analyses of
public health data, written as Quarto vignettes. Each one states its
question, documents where the data come from, describes the variables,
reports the results, and is open about the limitations.

**Project website:** <https://ivvvvvvvy123.github.io/finalproject/>

## Project Contents

### 1. Sleep duration and depressive symptoms in US adults (NHANES)

Using the National Health and Nutrition Examination Survey (through the
`NHANES` R package), this analysis wants to know if self-reported sleep
duration is associated with depressive symptoms in adults, and whether
physical activity is correlated with sleep trouble.

- In adjusted logistic regression (including age, gender, BMI), adults
  sleeping 5 hours or less had about 2.5 times the odds of reporting
  depressive symptoms compared with those sleeping 7-8 hours. Longer
  sleep (\>=9 hours) was also associated with higher odds.
- Physical activity showed no clear association with sleep trouble after
  adjustment.

Read the vignette: [Sleep Duration and Depressive
Symptoms](https://ivvvvvvvy123.github.io/finalproject/articles/nhanes_sleep.html)

### 2. Reported waterborne disease outbreaks in the US (CDC)

Using CDC outbreak surveillance data retrieved from the data.cdc.gov API
(the `waterborne` dataset in this package), this analysis describes how
reported waterborne outbreaks have changed over time and how they differ
across US regions. It includes a worked example of turning a nested list
of 66,713 records into a tidy data frame.

- Waterborne outbreaks are 3,106 of the 66,713 records; *Legionella
  pneumophila* is the most commonly identified cause.
- Over the last 15 years there is no clear trend in the number of
  reported outbreaks.
- The North Central region reports the most outbreaks, and a few very
  large outbreaks dominate totals of illnesses.

Read the vignette: [Temporal and Geographic Patterns of Waterborne
Outbreaks](https://ivvvvvvvy123.github.io/finalproject/articles/waterborne_trends.html)

- **Project proposal:**
  [proposal](https://ivvvvvvvy123.github.io/finalproject/articles/proposal.html)
  describes the research questions, variables and planned methods.
- **Data documentation:** see the *Reference* page of the website for
  descriptions of the data sets included in the package (`waterborne`,
  `cdcmurd`, `cdcfiremort`, `gunleg`). \## Install and reproduce

``` r

# install.packages("devtools")
devtools::install_github("ivvvvvvvy123/finalproject")

# load the data
data("waterborne", package = "finalproject")
```

The vignette source files are in the `vignettes/` folder. The vignettes
need the packages `NHANES`, `dplyr`, `ggplot2` and `quarto`, which are
listed in the `DESCRIPTION` file.

Both analyses are observational. They describe associations and reported
events, not causes/true incidence. Each vignette ends with a section on
limitations.
