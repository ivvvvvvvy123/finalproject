# Project Proposal

**To:** BST260 Teaching Team, Fall 2026

## Project Overview

This project develops an R package, `finalproject`, and a public pkgdown
website with two reproducible analytical vignettes. The first uses
NHANES data to study sleep and depressive symptoms in US adults. The
second uses CDC outbreak surveillance data to describe reported
waterborne disease outbreaks over time and across US regions.

## Vignette 1: Sleep Duration and Depressive Symptoms in US Adults

**Data source:** National Health and Nutrition Examination Survey
(NHANES), distributed through the `NHANES` R package (2009-2010 and
2011-2012 cycles).

**Research question.** Among US adults, is self-reported sleep duration
associated with having depressive symptoms?

A secondary question asks whether physical activity is associated with
self-reported sleep trouble.

**Unit of analysis and population.** The unit is an individual survey
participant. The population is US adults aged 18 years and older who
have the relevant variables recorded.

**Exposure.** `SleepHrsNight`, usual hours of sleep on weekdays or
workdays, grouped into four categories: 5 hours or fewer, 6 hours, 7-8
hours (reference), and 9 hours or more. Participants with missing sleep
hours are excluded from this analysis (complete-case approach), and the
amount of missingness is reported.

**Outcome.** `Depressed`, the self-reported frequency of feeling down,
depressed or hopeless (None, Several days, Most days). It is collapsed
to a binary outcome, any depressive symptoms (Several or Most days)
versus none, which makes the outcome categorical.

**Confounders.** Chosen from subject-matter reasoning before looking at
the data: age, gender and body mass index (BMI), each plausibly related
to both sleep habits and depression.

**Methods.** Descriptive statistics and missingness summaries, graphical
comparisons across sleep groups, and a logistic regression adjusted for
the confounders above. The results are reported as adjusted odds ratios
with 95% confidence intervals. The secondary question uses the same
approach, with physical activity as the exposure and sleep trouble as
the outcome.

**Limitations.** NHANES is observational and cross-sectional, so the
direction of association is unknown. Sleep, depressive symptoms and
physical activity are self-reported. Complete-case analysis may be
biased, and the resampled `NHANES` data frame is treated as a simple
random sample, so survey weights are not used. The analysis makes no
causal claims.

## Vignette 2: Temporal and Geographic Patterns of Waterborne Disease Outbreaks

**Data source:** CDC enteric disease outbreak surveillance data
retrieved from the data.cdc.gov API and stored as `waterborne` in the
`finalproject` package.

**Research questions.**

1.  How has the number of reported waterborne outbreaks changed over
    time?
2.  Do reported outbreaks differ across US regions?

**Unit of analysis and population.** The unit is a reported outbreak.
The population is outbreaks reported to CDC in the United States whose
primary transmission mode is water.

**Data preparation.** The data are a list of 66,713 records with a
varying set of fields. They will be converted to a data frame by
extracting year, month, state, transmission mode, etiology, illnesses
and deaths, converting numeric fields from text, and documenting
missingness.

**Measures.** The main measures are the number of reported outbreaks per
year, the number of reported illnesses, and counts by US Census region
(from `state.region`). Etiology is described as supporting information.

**Methods.** Descriptive statistics, time-series plots, regional tables
and bar charts, and a quasi-Poisson regression of yearly outbreak counts
on year over the most recent 15 years.

**Limitations.** The data capture reported outbreaks, not true
incidence, and reporting systems and practices have changed over time.
States differ in reporting capacity, and no population denominators are
available, so counts are not rates. The analysis is descriptive.

## Expected Deliverables

- A valid R package named `finalproject`.
- A public pkgdown website hosted through GitHub Pages.
- Two analytical vignettes using two different datasets.
- Documentation of data provenance, descriptive statistics,
  investigative objectives, findings and limitations.
- Reproducible R code supporting all analyses.
