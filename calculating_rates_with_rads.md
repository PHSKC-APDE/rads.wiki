# Calculating rates with rads


# Introduction

Many public health metrics are simple counts or
means/proportions/fractions. The `rads::calc()` function was created to
calculate these metrics from survey and line-level data. However, there
are certain metrics and datasets (e.g., death & CHARS) where **true
rates –** ***with a population denominator*** – are of interest. Most of
the time these rates need to be
[age-adjusted](https://github.com/PHSKC-APDE/rads/wiki/age_standardize)
and most of the time we adjust to the US 2000 Standard Population with
11 age groups (see `rads.data::population_reference_pop_11_age_groups`).
The [rads package](https://github.com/PHSKC-APDE/rads/) has a suite of
tools that were developed to facilitate these types of analyses. This
vignette explains how to use these tools in **four steps**.

# The four steps: an overview

**STEP 1:** Create a **summary table of event counts** (deaths,
hospitalizations, etc.) **by single year age groups and strata** of
interest. For example, part of your table might look like this:

| event_name | counts | age | year | region  |
|:-----------|:-------|:----|:-----|:--------|
| CVD death  | 26     | 47  | 2021 | Seattle |
| CVD death  | 17     | 47  | 2021 | North   |
| CVD death  | 28     | 47  | 2021 | East    |
| CVD death  | 36     | 47  | 2021 | South   |
| CVD death  | 23     | 48  | 2021 | Seattle |
| CVD death  | 28     | 48  | 2021 | North   |
| CVD death  | 36     | 48  | 2021 | East    |
| CVD death  | 24     | 48  | 2021 | South   |

**STEP 2:** Create a **table of population** denominators corresponding
to the ages and demographics in the table created in Step 1.

| age | year | region  | population |
|:----|:-----|:--------|:-----------|
| 47  | 2021 | Seattle | 11353      |
| 47  | 2021 | North   | 347        |
| 47  | 2021 | East    | 8203       |
| 47  | 2021 | South   | 6432       |
| 48  | 2021 | Seattle | 3543       |
| 48  | 2021 | North   | 3041       |
| 48  | 2021 | East    | 425        |
| 48  | 2021 | South   | 7124       |

**STEP 3: Merge** the denominators (population) onto the table with the
numerators (counts) using age and the strata of interest.

| event_name | counts | age | year | region  | population |
|:-----------|:-------|:----|:-----|:--------|:-----------|
| CVD death  | 26     | 47  | 2021 | Seattle | 11353      |
| CVD death  | 17     | 47  | 2021 | North   | 347        |
| CVD death  | 28     | 47  | 2021 | East    | 8203       |
| CVD death  | 36     | 47  | 2021 | South   | 6432       |
| CVD death  | 23     | 48  | 2021 | Seattle | 3543       |
| CVD death  | 28     | 48  | 2021 | North   | 3041       |
| CVD death  | 36     | 48  | 2021 | East    | 425        |
| CVD death  | 24     | 48  | 2021 | South   | 7124       |

**STEP 4:** Use
[**rads::age_standardize()**](https://github.com/PHSKC-APDE/rads/wiki/age_standardize)
to calculate the crude and age-adjusted rates

# The four steps: example 1

As a simple example, let’s assess the death rate from falls in
2019-2023, by intent.

### STEP 1: Create a summary **table of event counts**

We will load sample death data using `rads.data::synthetic_death` and
use `rads::death_injury_matrix_count` to process the ICD-10 death codes
into human readable mechanisms and intents.

Let’s grab the data from
[`rads.data`](https://github.com/PHSKC-APDE/rads.data):

``` r
deaths <- rads.data::synthetic_death

deaths <- deaths[year %in% 2019:2023]

deaths <- deaths[, .(year, age, underlying_cod_code)]
```

Now, let’s identify the deaths from falls using the
`rads::death_injury_matrix_count` function. To learn about this
function, type `?death_injury_matrix_count` in your console or walk
through the [death_functions
wiki](https://github.com/PHSKC-APDE/rads/wiki). For now, just trust that
this is the correct syntax:

``` r
deaths <- death_injury_matrix_count(ph.data = deaths,
                                    intent = "*", # all five intents
                                    mechanism = "fall",
                                    icdcol = 'underlying_cod_code',
                                    by = 'age')
head(deaths[deaths > 9])
```

| mechanism | intent     | deaths | age |
|:----------|:-----------|-------:|----:|
| Fall      | Any intent |     15 |  57 |
| Fall      | Any intent |     17 |  59 |
| Fall      | Any intent |     11 |  60 |
| Fall      | Any intent |     10 |  61 |
| Fall      | Any intent |     13 |  62 |
| Fall      | Any intent |     12 |  63 |

Glancing at the output from the `death_injury_matrix_count` function, we
see that we have **aggregated** `deaths` by `age` and stratified by
`intent`. This is all we really need. Let’s tidy our data set and rename
the `deaths` column:

``` r
deaths <- deaths[, .(mechanism, intent, age, count = deaths)]
head(deaths[count > 9])
```

| mechanism | intent     | age | count |
|:----------|:-----------|----:|------:|
| Fall      | Any intent |  57 |    15 |
| Fall      | Any intent |  59 |    17 |
| Fall      | Any intent |  60 |    11 |
| Fall      | Any intent |  61 |    10 |
| Fall      | Any intent |  62 |    13 |
| Fall      | Any intent |  63 |    12 |

Congratulations, you’ve completed step 1.

### STEP 2: Create a table of **population denominators**

Let’s load some population data using `rads.data::synthetic_pop`

``` r
population <- rads.data::synthetic_population

population <- population[year %in% 2019:2023]
  
head(population)
```

| year | gender | race | age | pop | creation_date |
|:-----|:-------|:-----|----:|----:|:--------------|
| 2019 | Female | AIAN |   0 | 512 | 2026-07-23    |
| 2019 | Female | AIAN |   1 | 553 | 2026-07-23    |
| 2019 | Female | AIAN |   2 | 588 | 2026-07-23    |
| 2019 | Female | AIAN |   3 | 575 | 2026-07-23    |
| 2019 | Female | AIAN |   4 | 540 | 2026-07-23    |
| 2019 | Female | AIAN |   5 | 585 | 2026-07-23    |

Note that the populations are for individual years, but we want the
population for the entirety of 2019-2023. We also only need the `age`
and `pop` columns for our analysis. So, let’s aggregate the `pop` by
`age`.

``` r
population <- population[, .(pop = sum(pop)), .(age)]
head(population)
```

| age |    pop |
|----:|-------:|
|   0 | 419574 |
|   1 | 426155 |
|   2 | 433022 |
|   3 | 442170 |
|   4 | 447461 |
|   5 | 454298 |

Since we are interested in strata (i.e., `intent`), we will need a
complete set of population data for each stratum.

``` r
population <- rbindlist(lapply(X = 1:length(unique(deaths$intent)),
                               FUN = function(X){
                                 temp <- copy(population)[, intent := unique(deaths$intent)[X]]
                                 }))
population[, .N, intent] # confirm that have 101 rows per intent
```

| intent                 |   N |
|:-----------------------|----:|
| Any intent             | 101 |
| Homicide               | 101 |
| Legal intervention/war | 101 |
| Suicide                | 101 |
| Undetermined           | 101 |
| Unintentional          | 101 |

### STEP 3: **Merge** the denominators onto the numerators

The title says it all:

``` r
deaths <- merge(deaths, 
                population, 
                by = c('age', 'intent'), 
                all.x = F, # drop if death strata do not match a population
                all.y = T) # keep population data if do not have deaths
deaths[is.na(count), count := 0] # formally set rows with zero counts to zero
head(deaths[count > 9]) # only display non-suppressed data
```

| age | intent        | mechanism | count |    pop |
|----:|:--------------|:----------|------:|-------:|
|  57 | Any intent    | Fall      |    15 | 477741 |
|  57 | Unintentional | Fall      |    13 | 477741 |
|  59 | Any intent    | Fall      |    17 | 483220 |
|  59 | Unintentional | Fall      |    15 | 483220 |
|  60 | Any intent    | Fall      |    11 | 483300 |
|  60 | Unintentional | Fall      |    10 | 483300 |

**Why `all.y = T` matters:** `death_injury_matrix_count()` only has rows
for ages and intents that appear in the death data. If nobody aged 12
died from an unintentional fall, there is no row for it. Keeping every
row of the (complete) population table and setting the missing counts to
zero adds those rows back. Without them, the people of those ages would
be left out of the rate even though they had zero deaths. The same
deaths spread over fewer people give a rate that is too high. An
alternative is to use `complete_counts()` on the counts before merging,
e.g., `complete_counts(deaths, counts = 'count', age = 0:100)`. See
`?complete_counts` for details.

### STEP 4: Use [rads::age_standardize()](https://github.com/PHSKC-APDE/rads/wiki/age_standardize)

The documentation tells us that `rads::age_standardize` needs a data set
with either an `age` or `agecat` column. Since we have the former, we
are good to go as long as we choose the correct reference population.
Typing `list_ref_pop` will show you all the available reference
populations, however we already know that DOH uses the 2000 US standard
population with 11 age groups, so we can plug that into the function.

``` r
est <- age_standardize(ph.data = deaths,
                       ref.popname = "2000 U.S. Std Population (11 age groups)",
                       collapse = T,
                       my.count = 'count',
                       my.pop = 'pop',
                       per = 100000,
                       conf.level = 0.95, 
                       by = 'intent')
head(est)
```

| intent | count | pop | crude.rate | crude.lci | crude.uci | adj.rate | adj.lci | adj.uci | reference_pop |
|:---|---:|---:|---:|---:|---:|---:|---:|---:|:---|
| Any intent | 1629 | 38870661 | 4.1908 | 3.9898 | 4.3994 | 3.7003 | 3.5213 | 3.8870 | 2000 U.S. Std Population (11 age groups) |
| Homicide | 0 | 38870661 | 0.0000 | 0.0000 | 0.0095 | 0.0000 | 0.0000 | 0.0121 | 2000 U.S. Std Population (11 age groups) |
| Legal intervention/war | 0 | 38870661 | 0.0000 | 0.0000 | 0.0095 | 0.0000 | 0.0000 | 0.0121 | 2000 U.S. Std Population (11 age groups) |
| Suicide | 45 | 38870661 | 0.1158 | 0.0844 | 0.1549 | 0.1146 | 0.0832 | 0.1548 | 2000 U.S. Std Population (11 age groups) |
| Undetermined | 7 | 38870661 | 0.0180 | 0.0072 | 0.0371 | 0.0170 | 0.0067 | 0.0368 | 2000 U.S. Std Population (11 age groups) |
| Unintentional | 1577 | 38870661 | 4.0570 | 3.8593 | 4.2623 | 3.5687 | 3.3934 | 3.7518 | 2000 U.S. Std Population (11 age groups) |

Here we see that the **crude** and **adjusted** fall death rates are
relatively similar. We also see that the vast majority of fall related
deaths are unintentional.

# The four steps: example 2

In this example we will calculate the adjusted rate of deaths from
***any cause*** in 2019, stratified by race.

### STEP 1: Create a summary **table of event counts**

``` r
deaths <- rads.data::synthetic_death
deaths <- deaths[year == 2019]
deaths <- deaths[, .(year, age, race)]
head(deaths)
```

        year   age   race
       <int> <int> <char>
    1:  2019    52  White
    2:  2019    87  White
    3:  2019    78  Asian
    4:  2019    83  White
    5:  2019    73   AIAN
    6:  2019    39  White

| year | age | race  |
|-----:|----:|:------|
| 2019 |  52 | White |
| 2019 |  87 | White |
| 2019 |  78 | Asian |
| 2019 |  83 | White |
| 2019 |  73 | AIAN  |
| 2019 |  39 | White |

Remember that step 1 is supposed to create a **summary** table. So,
let’s collapse/aggregate/sum the data to get the count of deaths by age
and race:

``` r
deaths <- deaths[, .(count = .N), .(age, race)]
head(deaths)
```

| age | race  | count |
|----:|:------|------:|
|  52 | White |    99 |
|  87 | White |   364 |
|  78 | Asian |    12 |
|  83 | White |   371 |
|  73 | AIAN  |     9 |
|  39 | White |    42 |

Finally, let’s take a peek at the number of deaths by race:

``` r
deaths[, .(count = sum(count)), race]
```

| race     | count |
|:---------|------:|
| White    | 14005 |
| Asian    |   668 |
| AIAN     |   248 |
| NHPI     |   124 |
| Black    |   562 |
| Hispanic |   756 |
| Multiple |   259 |

This table of deaths by race shows that the number of deaths among White
residents (14,005) is more than 18 times higher than that among the next
highest racial group (Asian = 668). Does that mean the death *rates*
among White residents are also exceptionally high? Let’s get the
corresponding population data and find out.

### STEP 2: Create a table of **population denominators**

``` r
population <- rads.data::synthetic_population

population <- population[year == 2019]

# aggregate to pop per race and age
population <- population[, .(pop = sum(pop)), .(race, age)]

head(population)
```

| race | age |  pop |
|:-----|----:|-----:|
| AIAN |   0 | 1038 |
| AIAN |   1 | 1077 |
| AIAN |   2 | 1166 |
| AIAN |   3 | 1129 |
| AIAN |   4 | 1106 |
| AIAN |   5 | 1246 |

Let’s confirm that we have complete population data set (ages 0 to 100)
for each race.

``` r
population[, .N, race]
```

| race     |   N |
|:---------|----:|
| AIAN     | 101 |
| Asian    | 101 |
| Black    | 101 |
| Hispanic | 101 |
| Multiple | 101 |
| NHPI     | 101 |
| White    | 101 |

### STEP 3: **Merge** the denominators onto the numerators

Just do it!

``` r
deaths <- merge(deaths, 
                population, 
                by = c('race', 'age'), 
                all.x = F, 
                all.y = T) 
deaths[is.na(count), count := 0] # set rows with zero counts to zero
head(deaths)
```

| race | age | count |  pop |
|:-----|----:|------:|-----:|
| AIAN |   0 |     1 | 1038 |
| AIAN |   1 |     0 | 1077 |
| AIAN |   2 |     0 | 1166 |
| AIAN |   3 |     0 | 1129 |
| AIAN |   4 |     0 | 1106 |
| AIAN |   5 |     0 | 1246 |

### STEP 4: Use [rads::age_standardize()](https://github.com/PHSKC-APDE/rads/wiki/age_standardize)

``` r
est <- age_standardize(ph.data = deaths,
                       ref.popname = "2000 U.S. Std Population (11 age groups)",
                       collapse = T,
                       my.count = 'count',
                       my.pop = 'pop',
                       per = 100000,
                       conf.level = 0.95, 
                       by = 'race')
head(est)
```

| race | count | pop | crude.rate | crude.lci | crude.uci | adj.rate | adj.lci | adj.uci | reference_pop |
|:---|---:|---:|---:|---:|---:|---:|---:|---:|:---|
| AIAN | 248 | 91274 | 271.7094 | 238.9424 | 307.7149 | 379.5440 | 331.0209 | 433.7394 | 2000 U.S. Std Population (11 age groups) |
| Asian | 668 | 702410 | 95.1012 | 88.0251 | 102.5946 | 112.6910 | 104.1345 | 121.7917 | 2000 U.S. Std Population (11 age groups) |
| Black | 562 | 291484 | 192.8065 | 177.1934 | 209.4266 | 317.2199 | 289.7265 | 346.7764 | 2000 U.S. Std Population (11 age groups) |
| Hispanic | 756 | 1046760 | 72.2229 | 67.1657 | 77.5600 | 212.9067 | 197.0148 | 229.7995 | 2000 U.S. Std Population (11 age groups) |
| Multiple | 259 | 472065 | 54.8653 | 48.3863 | 61.9702 | 120.7924 | 105.5006 | 137.8214 | 2000 U.S. Std Population (11 age groups) |
| NHPI | 124 | 60760 | 204.0816 | 169.7445 | 243.3251 | 579.1179 | 468.4835 | 710.7545 | 2000 U.S. Std Population (11 age groups) |

Reviewing the age adjusted rates (`adj.rate`) in this *synthetic data
analysis*, we see that the rate of death for White residents is middle
of the road (205). Their rate is much higher than those for Asian
residents (113) and lower than those for American Indian Alaska Native
residents (380).

### (OPTIONAL) Calculating the standard error (SE) and relative standard error (RSE)

The method used by rads to calculate the confidence intervals is that
recommended by WA DOH, i.e., the [Fay-Feuer
method](https://wonder.cdc.gov/controller/pdf/FayFeuerConfidenceIntervals.pdf).
Unfortunately, this method does not have a corresponding SE. APDE
consulted with a WA DOH biostatistician who said, **“*SE’s are not
particularly useful for approximating the sampling distribution on the
scale of adjusted rates*.”** We therefore calculate **approximations**
of the SE and RSE, as suggested by various state health departments.
This means that the SE will be internally inconsistent with the
confidence intervals … *c’est la vie!*

For reference, here are the approximations:
$$SE = {\text{adjusted rate} \over{\sqrt{{\text{number of cases}}}}}$$

$$RSE = {1 \over{\sqrt{\text{number of cases}}}}$$

# Conclusion

We hope this vignette has convinced you of two things:

1.  Age-adjusted rates are important because they can (sometimes) tell a
    different story compared to crude rates and counts!
2.  Calculating age-adjusted rates within the PHSKC universe is readily
    doable if you follow the four basic steps:
    1.  Create a summary table by age and strata of interest

    2.  Create an appropriate matching population table

    3.  Merge the population data onto the summary table

    4.  Use `rads::age_standardize()`

If you’ve walked through this vignette and more or less understood
what’s going on, you’re in good shape! If you’re still confused, please
walk through it again and then reach out if you still have questions.
Good luck!

– *Updated December 01, 2026 (rads v2.1.0)*
