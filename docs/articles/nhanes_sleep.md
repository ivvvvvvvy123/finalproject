# Sleep Duration and Depressive Symptoms in US Adults (NHANES)

## 1. Investigative objectives

**Primary question.** Among US adults, is self-reported sleep duration
associated with the frequency of depressive symptoms?

**Secondary question.** Is being physically active associated with
self-reported sleep trouble?

Both questions are associational. The study is observational and the
analysis makes no causal claims.

## 2. Data provenance

- **Source:** the National Health and Nutrition Examination Survey
  (NHANES), run by the US CDC National Center for Health Statistics
  (NCHS), https://www.cdc.gov/nchs/nhanes/.
- **Access:** the `NHANES` R package (data frame `NHANES`), which
  contains the 2009-2010 and 2011-2012 survey cycles.
- **Sampling note:** per the package documentation, the 10,000-row
  `NHANES` data frame was resampled from the raw survey so it can be
  treated approximately as a simple random sample of the US population.
  Survey weights are therefore not used here. This is a simplification
  and is listed under limitations. The `NHANESraw` data frame keeps the
  original design variables.
- **Variables used**

| Variable | Meaning | Role |
|----|----|----|
| `SleepHrsNight` | self-reported usual hours of sleep on weekdays or workdays | exposure |
| `Depressed` | self-reported number of days feeling down, depressed or hopeless (None, Several, Most) | outcome (Q1) |
| `PhysActive` | participates in moderate or vigorous sports or fitness activity (Yes/No) | exposure (Q2) |
| `SleepTrouble` | told a doctor or health professional of trouble sleeping (Yes/No) | outcome (Q2) |
| `Age`, `Gender`, `BMI` | demographics and body mass index | confounders |

Confounders were chosen on subject-matter grounds before looking at the
data: age, gender and BMI are all related to sleep habits and to
depression.

## 3. Analytic sample and missingness

``` r

dat <- NHANES |>
  filter(Age >= 18) |>
  select(ID, Age, Gender, BMI, SleepHrsNight, SleepTrouble, Depressed, PhysActive)

n_adults <- nrow(dat)
n_adults
```

    [1] 7481

Missingness in each variable among the 7481 adults:

``` r

miss <- sapply(dat, function(x) mean(is.na(x)))
miss_df <- data.frame(variable = names(miss), pct_missing = round(100 * miss, 1))
knitr::kable(miss_df, row.names = FALSE)
```

| variable      | pct_missing |
|:--------------|------------:|
| ID            |         0.0 |
| Age           |         0.0 |
| Gender        |         0.0 |
| BMI           |         0.9 |
| SleepHrsNight |         0.2 |
| SleepTrouble  |         0.0 |
| Depressed     |        10.8 |
| PhysActive    |         0.0 |

For Question 1 we use complete cases on sleep, depression, age, gender
and BMI. For Question 2 we use complete cases on physical activity,
sleep trouble, age, gender and BMI. Complete-case analysis assumes that
missingness is unrelated to the outcome given the covariates. That
assumption is not checked here (see limitations).

``` r

q1 <- dat |>
  filter(!is.na(SleepHrsNight), !is.na(Depressed), !is.na(BMI)) |>
  mutate(
    sleep_cat = cut(SleepHrsNight, breaks = c(0, 5, 6, 8, 24),
                    labels = c("<=5 h", "6 h", "7-8 h", ">=9 h")),
    sleep_cat = relevel(sleep_cat, ref = "7-8 h"),
    any_dep = as.integer(Depressed %in% c("Several", "Most"))
  )
nrow(q1)
```

    [1] 6609

Sleep duration is grouped so that 7-8 hours, the commonly recommended
range, is the reference group. The binary outcome `any_dep` is 1 if the
person reports depressive feelings on several days or most days.

## 4. Descriptive statistics

``` r

summary(q1$SleepHrsNight)
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max.
       2.00    6.00    7.00    6.92    8.00   12.00 

``` r

q1 |>
  count(Depressed) |>
  mutate(pct = round(100 * n / sum(n), 1)) |>
  knitr::kable()
```

| Depressed |    n |  pct |
|:----------|-----:|-----:|
| None      | 5205 | 78.8 |
| Several   |  992 | 15.0 |
| Most      |  412 |  6.2 |

``` r

q1 |>
  group_by(sleep_cat) |>
  summarise(n = n(),
            mean_age = round(mean(Age), 1),
            mean_BMI = round(mean(BMI), 1),
            pct_female = round(100 * mean(Gender == "female"), 1),
            pct_any_dep = round(100 * mean(any_dep), 1)) |>
  knitr::kable()
```

| sleep_cat |    n | mean_age | mean_BMI | pct_female | pct_any_dep |
|:----------|-----:|---------:|---------:|-----------:|------------:|
| 7-8 h     | 3751 |     46.5 |     28.4 |       49.6 |        16.4 |
| \<=5 h    |  807 |     46.9 |     29.9 |       50.2 |        33.7 |
| 6 h       | 1554 |     45.7 |     29.0 |       45.0 |        25.5 |
| \>=9 h    |  497 |     47.2 |     28.9 |       60.2 |        24.1 |

``` r

q1 |>
  count(sleep_cat, Depressed) |>
  group_by(sleep_cat) |>
  mutate(prop = n / sum(n)) |>
  ggplot(aes(sleep_cat, prop, fill = Depressed)) +
  geom_col() +
  labs(x = "Usual sleep duration", y = "Proportion",
       title = "Depressive symptom frequency by sleep duration")
```

![](nhanes_sleep_files/figure-html/plot1-1.png)

## 5. Question 1: sleep duration and depressive symptoms

A logistic regression models the odds of reporting any depressive
symptoms, adjusted for age, gender and BMI.

``` r

m1 <- glm(any_dep ~ sleep_cat + Age + Gender + BMI, data = q1, family = binomial)
est <- cbind(OR = coef(m1), confint.default(m1))
res1 <- data.frame(term = rownames(est), round(exp(est), 2), row.names = NULL)
names(res1) <- c("term", "OR", "lower95", "upper95")
knitr::kable(res1)
```

| term            |   OR | lower95 | upper95 |
|:----------------|-----:|--------:|--------:|
| (Intercept)     | 0.17 |    0.13 |    0.24 |
| sleep_cat\<=5 h | 2.54 |    2.14 |    3.01 |
| sleep_cat6 h    | 1.77 |    1.53 |    2.04 |
| sleep_cat\>=9 h | 1.55 |    1.24 |    1.94 |
| Age             | 1.00 |    0.99 |    1.00 |
| Gendermale      | 0.67 |    0.59 |    0.76 |
| BMI             | 1.02 |    1.01 |    1.03 |

``` r

res1 |>
  filter(grepl("sleep_cat", term)) |>
  ggplot(aes(OR, term)) +
  geom_point() +
  geom_errorbarh(aes(xmin = lower95, xmax = upper95), height = 0.2) +
  geom_vline(xintercept = 1, linetype = 2) +
  labs(x = "Adjusted odds ratio (reference: 7-8 h)", y = NULL)
```

![](nhanes_sleep_files/figure-html/forest1-1.png)

**Interpretation.** The analysis includes 6609 adults. Compared with
adults who sleep 7-8 hours, those who sleep 5 hours or less have about
2.5 times the odds of reporting depressive symptoms (adjusted OR 2.54,
95% CI 2.14-3.01). Adults who sleep 6 hours have 1.77 times the odds
(1.53-2.04), and those who sleep 9 hours or more have 1.55 times the
odds (1.24-1.94). All three intervals lie well above 1. The pattern is
therefore U-shaped: the odds are highest for the shortest sleepers, and
long sleepers also differ from the reference group, though less
strongly. Men have lower odds of reporting depressive symptoms than
women (OR 0.67, 0.59-0.76), higher BMI is associated with slightly
higher odds (OR 1.02 per unit, 1.01-1.03), and age shows no clear
association (OR 1.00).

## 6. Question 2: physical activity and sleep trouble

``` r

q2 <- dat |>
  filter(!is.na(PhysActive), !is.na(SleepTrouble), !is.na(BMI)) |>
  mutate(trouble = as.integer(SleepTrouble == "Yes"))

q2 |>
  group_by(PhysActive) |>
  summarise(n = n(), pct_sleep_trouble = round(100 * mean(trouble), 1)) |>
  knitr::kable()
```

| PhysActive |    n | pct_sleep_trouble |
|:-----------|-----:|------------------:|
| No         | 3488 |              27.2 |
| Yes        | 3926 |              24.9 |

``` r

m2 <- glm(trouble ~ PhysActive + Age + Gender + BMI, data = q2, family = binomial)
est2 <- cbind(OR = coef(m2), confint.default(m2))
res2 <- data.frame(term = rownames(est2), round(exp(est2), 2), row.names = NULL)
names(res2) <- c("term", "OR", "lower95", "upper95")
knitr::kable(res2)
```

| term          |   OR | lower95 | upper95 |
|:--------------|-----:|--------:|--------:|
| (Intercept)   | 0.12 |    0.09 |    0.16 |
| PhysActiveYes | 1.03 |    0.92 |    1.14 |
| Age           | 1.01 |    1.01 |    1.02 |
| Gendermale    | 0.66 |    0.59 |    0.73 |
| BMI           | 1.02 |    1.01 |    1.03 |

## 7. Limitations

- **Observational and cross-sectional.** Sleep and depression are
  measured at the same time, so the direction of any association is
  unknown. Depression can shorten or lengthen sleep as well as the
  reverse.
- **Self-report.** Sleep duration, depressive symptoms and physical
  activity are all self-reported and may be misreported. Sleep trouble
  records whether a person has told a health professional, not a
  clinical measure.
- **Missing data.** Some variables have noticeable missingness, and
  complete-case analysis may be biased if missingness depends on the
  outcome.
- **Survey design.** The analysis treats the resampled data as a simple
  random sample and ignores survey weights, strata and clusters.
  Standard errors and population-level claims should be interpreted with
  that in mind.
- **Residual confounding.** Other factors such as income, medication
  use, shift work and chronic disease are not adjusted for.
- **Coarse outcome.** Collapsing Several and Most into “any” loses
  information on severity.

## 8. Conclusions

Among US adults in NHANES, both short and long self-reported sleep were
associated with higher odds of depressive symptoms than 7-8 hours of
sleep, with the strongest association for 5 hours or less (adjusted OR
2.54). The proportion reporting any depressive symptoms rose from 16.4%
among 7-8 hour sleepers to 33.7% among those sleeping 5 hours or less.
Physical activity showed no clear association with sleep trouble after
adjustment (OR 1.03, 95% CI 0.92-1.14), even though the unadjusted
proportions were 27.2% for inactive adults and 24.9% for active adults.
Because the data are cross-sectional and self-reported, and because
10.8% of adults had missing depression data, these results show
association only and do not show that sleep affects depression or the
reverse.

A second finding concerns data quality: the depression question has by
far the most missing data of any variable used (10.8%), so the
complete-case sample of 6609 adults may not represent all adults aged 18
and over.
