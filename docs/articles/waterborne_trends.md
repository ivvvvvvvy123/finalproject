# Temporal and Geographic Patterns of Reported Waterborne Disease Outbreaks (CDC)

## 1. Investigative objectives

1.  How has the number of reported waterborne disease outbreaks changed
    over time?
2.  Do reported outbreaks, and the illnesses they cause, differ across
    US regions?

These are descriptive questions about *reported* outbreaks. The data
cannot estimate the true incidence of disease, and the analysis makes no
causal claims.

## 2. Data provenance

- **Source:** the US CDC enteric disease outbreak surveillance data on
  data.cdc.gov, retrieved through the CDC Socrata API
  (`https://data.cdc.gov/api/v3/views/5xkq-dg7x/query.json`). The
  retrieval was demonstrated in BST260 under “Exploring the US CDC API”.
- **Access in this project:** the object `waterborne` in the
  `finalproject` package, loaded with
  `data("waterborne", package = "finalproject")`.
- **Structure:** a list of 66,713 records. Each record is itself a list,
  and records do not all have the same fields (for example, food-related
  fields are present only for some records). The first four fields
  (`:id`, `:version`, `:created_at`, `:updated_at`) are API metadata.
- **Variables used**

| Variable | Meaning |
|----|----|
| `year`, `month` | when the outbreak occurred (stored as text) |
| `state` | US state where the outbreak was reported |
| `primary_mode` | main transmission mode (for example Water, Food, Animal contact) |
| `etiology` | the identified cause (pathogen or chemical) |
| `illnesses`, `deaths` | number of reported illnesses and deaths (stored as text) |
| `water_exposure`, `water_type` | type of water exposure and water system |

## 3. Converting the nested list to a data frame

The list is converted by reading the fields we need from each record and
filling missing fields with `NA`. All values arrive as text, so the
numeric columns are converted explicitly.

``` r

data("waterborne", package = "finalproject")

fields <- c("year", "month", "state", "primary_mode", "etiology",
            "illnesses", "deaths", "water_exposure", "water_type")

get_field <- function(rec, nm) {
  v <- rec[[nm]]
  if (is.null(v)) NA_character_ else as.character(v)[1]
}

wb <- as.data.frame(
  lapply(setNames(fields, fields), function(nm) vapply(waterborne, get_field, character(1), nm = nm)),
  stringsAsFactors = FALSE
)

wb <- wb |>
  mutate(across(c(year, month, illnesses, deaths), ~ suppressWarnings(as.integer(.x))))

dim(wb)
```

    [1] 66713     9

## 4. Data quality and descriptive statistics

### Missingness

``` r

miss <- sapply(wb, function(x) mean(is.na(x)))
knitr::kable(data.frame(variable = names(miss), pct_missing = round(100 * miss, 1)),
             row.names = FALSE)
```

| variable       | pct_missing |
|:---------------|------------:|
| year           |         0.0 |
| month          |         0.0 |
| state          |         0.0 |
| primary_mode   |         0.0 |
| etiology       |        24.5 |
| illnesses      |         0.0 |
| deaths         |        11.9 |
| water_exposure |        95.3 |
| water_type     |        95.9 |

### Transmission modes

The data contain outbreaks with several transmission modes, not only
water. We use `primary_mode == "Water"` as the definition of a
waterborne outbreak.

``` r

wb |>
  count(primary_mode, sort = TRUE) |>
  mutate(pct = round(100 * n / sum(n), 1)) |>
  knitr::kable()
```

| primary_mode                                      |     n |  pct |
|:--------------------------------------------------|------:|-----:|
| Person-to-person                                  | 32414 | 48.6 |
| Food                                              | 24729 | 37.1 |
| Indeterminate/unknown                             |  5677 |  8.5 |
| Water                                             |  3106 |  4.7 |
| Animal contact                                    |   655 |  1.0 |
| Environmental contamination other than food/water |   132 |  0.2 |

``` r

water <- wb |>
  filter(primary_mode == "Water", !is.na(year))
nrow(water)
```

    [1] 3106

``` r

range(water$year)
```

    [1] 1971 2023

### Illnesses and deaths per outbreak

``` r

summary(water$illnesses)
```

        Min.  1st Qu.   Median     Mean  3rd Qu.     Max.
         2.0      3.0      9.0    210.8     31.0 403000.0 

``` r

summary(water$deaths)
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max.     NAs
     0.0000  0.0000  0.0000  0.2319  0.0000 50.0000     303 

The mean number of illnesses is far above the median, so a few very
large outbreaks dominate totals. The largest outbreaks are:

``` r

water |>
  arrange(desc(illnesses)) |>
  select(year, state, etiology, illnesses, deaths) |>
  slice_head(n = 5) |>
  knitr::kable()
```

| year | state        | etiology               | illnesses | deaths |
|-----:|:-------------|:-----------------------|----------:|-------:|
| 1993 | Wisconsin    | Cryptosporidium parvum |    403000 |     50 |
| 1987 | Georgia      | Cryptosporidium parvum |     13000 |      0 |
| 1983 | Pennsylvania | Unknown                |     11400 |      0 |
| 1991 | Puerto Rico  | Unknown                |      9847 |      0 |
| 1980 | Texas        | Unknown                |      8000 |      0 |

### Most common etiologies

``` r

water |>
  count(etiology, sort = TRUE) |>
  slice_head(n = 10) |>
  knitr::kable()
```

| etiology                |   n |
|:------------------------|----:|
| Legionella pneumophila  | 763 |
| Unknown                 | 421 |
| Cryptosporidium unknown | 212 |
| Giardia duodenalis      | 179 |
| Pseudomonas unknown     | 115 |
| Pseudomonas aeruginosa  | 105 |
| Shigella sonnei         |  85 |
| Cryptosporidium parvum  |  78 |
| NA                      |  76 |
| Cryptosporidium hominis |  75 |

## 5. Question 1: change over time

``` r

by_year <- water |>
  group_by(year) |>
  summarise(outbreaks = n(), illnesses = sum(illnesses, na.rm = TRUE), .groups = "drop")

ggplot(by_year, aes(year, outbreaks)) +
  geom_col() +
  labs(x = "Year", y = "Reported outbreaks",
       title = "Reported waterborne outbreaks by year")
```

![](waterborne_trends_files/figure-html/trend-1.png)

``` r

ggplot(by_year, aes(year, illnesses)) +
  geom_line() +
  labs(x = "Year", y = "Reported illnesses",
       title = "Reported illnesses in waterborne outbreaks by year")
```

![](waterborne_trends_files/figure-html/trend2-1.png)

A simple count model summarizes the recent trend. It uses a
quasi-Poisson regression of yearly outbreak counts on year, restricted
to the most recent 15 complete years in the data.

``` r

last_year <- max(by_year$year)
recent <- by_year |> filter(year >= last_year - 14)
fit <- glm(outbreaks ~ year, data = recent, family = quasipoisson)
est <- exp(c(coef(fit)["year"], confint.default(fit)["year", ]))
names(est) <- c("rate ratio per year", "lower95", "upper95")
round(est, 3)
```

    rate ratio per year             lower95             upper95
                  1.034               0.997               1.073 

A rate ratio below 1 would mean fewer reported outbreaks per year. This
describes reporting, not necessarily occurrence (see limitations).

## 6. Question 2: geographic differences

US Census regions are assigned from
[`datasets::state.region`](https://rdrr.io/r/datasets/state.html). The
District of Columbia and any non-state entries have no region and are
labelled “Other”.

``` r

region_lookup <- data.frame(state = state.name, region = as.character(state.region))
water <- water |>
  left_join(region_lookup, by = "state") |>
  mutate(region = ifelse(is.na(region), "Other", region))

by_region <- water |>
  group_by(region) |>
  summarise(outbreaks = n(),
            total_illnesses = sum(illnesses, na.rm = TRUE),
            median_illnesses = median(illnesses, na.rm = TRUE),
            .groups = "drop")
knitr::kable(by_region)
```

| region        | outbreaks | total_illnesses | median_illnesses |
|:--------------|----------:|----------------:|-----------------:|
| North Central |       938 |          437246 |              8.0 |
| Northeast     |       660 |           69091 |             13.0 |
| Other         |        27 |           22439 |             68.0 |
| South         |       833 |           63456 |              5.0 |
| West          |       648 |           62361 |             13.5 |

``` r

ggplot(by_region, aes(reorder(region, outbreaks), outbreaks)) +
  geom_col() +
  coord_flip() +
  labs(x = NULL, y = "Reported outbreaks",
       title = "Reported waterborne outbreaks by US region")
```

![](waterborne_trends_files/figure-html/regionplot-1.png)

``` r

water |>
  count(state, sort = TRUE) |>
  slice_head(n = 10) |>
  knitr::kable()
```

| state        |   n |
|:-------------|----:|
| Florida      | 287 |
| New York     | 216 |
| Pennsylvania | 216 |
| Minnesota    | 204 |
| Ohio         | 192 |
| Wisconsin    | 145 |
| Illinois     | 136 |
| Colorado     | 124 |
| California   |  88 |
| Michigan     |  88 |

These are counts, not rates. Large states can report more outbreaks
simply because they have more people and more water systems. Population
denominators are not part of this dataset.

## 7. Limitations

- **Reported outbreaks, not true incidence.** An outbreak appears only
  if someone detects, investigates and reports it. Small outbreaks and
  mild illnesses are under-detected.
- **Changing surveillance.** Reporting systems and practices have
  changed over the decades covered, so changes in counts over time can
  reflect changes in reporting rather than in disease. Check the CDC
  documentation for the system history before interpreting long-run
  trends.
- **State differences in reporting.** States differ in public health
  resources and reporting practices, so geographic differences are not a
  clean measure of risk.
- **No denominators.** Outbreak counts are not adjusted for population
  or number of water systems.
- **Missing and coded fields.** Some fields (such as etiology and
  illnesses) have missing values. All variables arrived as text and were
  converted, and any value that failed to convert became `NA`.
- **Definition of waterborne.** We used the primary transmission mode
  “Water”. Outbreaks with other primary modes that also involve water
  exposure are excluded.

## 8. Conclusions

Waterborne outbreaks (primary transmission mode “Water”) are a small
part of the data: 3,106 of 66,713 records (4.7%), with person-to-person
(48.6%) and food (37.1%) outbreaks far more common. Among waterborne
outbreaks, *Legionella pneumophila* is the most frequently identified
cause (763 outbreaks), followed by unknown causes and *Cryptosporidium*.
Over the most recent 15 years the number of reported outbreaks per year
changed little: the estimated rate ratio is 1.034 per year (95% CI
0.997-1.073), an interval that includes 1, so there is no clear trend.

By region, the North Central region reported the most outbreaks (938),
followed by the South (833), the Northeast (660) and the West (648).
Florida (287 outbreaks), New York and Pennsylvania (216 each) and
Minnesota (204) had the most reported outbreaks of any state. Outbreak
size is very skewed: the median outbreak has 9 illnesses but the mean is
210.8, and a few very large outbreaks (see the table in Section 4)
dominate the regional totals of illnesses. Median outbreak size is lower
in the South (5) and North Central (8) than in the Northeast (13) and
West (13.5).

These patterns describe reported outbreaks only. Changes in surveillance
systems and state reporting practices, together with the lack of
population denominators, mean that the differences over time and between
regions cannot be read as differences in true risk.
