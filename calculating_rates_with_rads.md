




# Introduction

Many PHSKC metrics are simple counts or means/proportions/fractions. The `rads::calc()` function was created to calculate these metrics from survey and line-level data. However, there are certain metrics and datasets (e.g., death & CHARS) where **true rates --** **with a population denominator** -- are of interest. Most of the time these rates need to be [age-adjusted](https://github.com/PHSKC-APDE/rads/wiki/age_standardize) and most of the time DOH and APDE adjust to the US 2000 Standard Population with 11 age groups (see `rads.data::population_reference_pop_11_age_groups`). The [rads package](https://github.com/PHSKC-APDE/rads/) has a suite of tools that were developed to facilitate these types of analyses. This vignette explains how to use these tools in **four steps**.

# The four steps: an overview

**STEP 1:** Create a **summary table of event counts** (deaths, hospitalizations, etc.) **by single year age groups and strata** of interest. For example, part of your your table might look like this:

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

**STEP 2:** Create a **table of population** denominators corresponding to the ages and demographics in the table created in Step 1.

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

**STEP 3: Merge** the denominators (population) onto the table with the numerators (counts) using age and the strata of interest.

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

**STEP 4:** Use [**rads::age_standardize()**](https://github.com/PHSKC-APDE/rads/wiki/age_standardize) to calculate the crude and age-adjusted rates

# The four steps: example 1

As a simple example, let's assess the King County death rate from falls in 2016 through 2020, by intent.

### STEP 1: Create a summary **table of event counts**

We will pull down the relevant death data using `rads::get_data_death` and use `rads::death_injury_matrix_count` to process the ICD-10 death codes into human readable mechanisms and intents.

Let's use `rads` to get our death data and check if it seems reasonable:


``` r
deaths <- get_data_death(cols = c('chi_age', 'chi_year', 'nonseattle', 
                                  'underlying_cod_code'), 
                               year = c(2016:2020), 
                               kingco = T)
names(deaths) 
```

```
## [1] "underlying_cod_code" "chi_year"            "chi_age"             "nonseattle"
```

``` r
nrow(deaths) # should be ~65,000 based on apriori knowledge
```

```
## [1] 67514
```

We see that the column names and the number of rows are what we expected. Now, let's identify the deaths from falls using the `rads::death_injury_matrix_count` function. To learn about this function, type `?death_injury_matrix_count` in your console or walk through the [death_functions wiki](https://github.com/PHSKC-APDE/rads/wiki). For now, just trust that this is the correct syntax:


``` r
deaths <- death_injury_matrix_count(ph.data = deaths,
                               intent = "*", # all five intents
                               mechanism = "fall",
                               icdcol = 'underlying_cod_code',
                               kingco = F, # False because already subset
                               group_by = 'chi_age') 
head(deaths[deaths >9]) # only display non-suppressed data
```


|mechanism |intent        | deaths| chi_age|
|:---------|:-------------|------:|-------:|
|Fall      |Unintentional |     10|      55|
|Fall      |Unintentional |     12|      56|
|Fall      |Unintentional |     12|      61|
|Fall      |Unintentional |     12|      62|
|Fall      |Unintentional |     13|      63|
|Fall      |Unintentional |     14|      64|

Glancing at the output from the `death_injury_matrix_count` function, we see the that we have **aggregated** `deaths` by `chi_age` and stratified by `intent`. This is all we really need. Let's tidy our data set and rename the two essential columns at the same time:


``` r
deaths <- deaths[, .(intent, age = chi_age, count = deaths)]
head(deaths[count >9]) # only display non-suppressed data
```


|intent        | age| count|
|:-------------|---:|-----:|
|Unintentional |  55|    10|
|Unintentional |  56|    12|
|Unintentional |  61|    12|
|Unintentional |  62|    12|
|Unintentional |  63|    13|
|Unintentional |  64|    14|

The table above confirms shows that we created a summary table of event (fall deaths) counts by age and intent. Congratulations, you've completed step 1.

### STEP 2: Create a table of **population denominators**

We can easily get the corresponding population data using [rads::get_population()](https://github.com/PHSKC-APDE/rads/wiki/get_population)


``` r
population <- rads::get_population(years = c(2016:2020), 
                                   geo_type = 'kc', 
                                   group_by = c('ages'))
head(population)
```


|        pop|geo_type |geo_id      |year      | age|gender       |race_eth                                                 |
|----------:|:--------|:-----------|:---------|---:|:------------|:--------------------------------------------------------|
|   8293.012|kc       |King County |2016-2020 |  93|Female, Male |AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White |
|  22562.026|kc       |King County |2016-2020 |  86|Female, Male |AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White |
|  90935.031|kc       |King County |2016-2020 |  68|Female, Male |AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White |
| 191097.948|kc       |King County |2016-2020 |  33|Female, Male |AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White |
| 152469.995|kc       |King County |2016-2020 |  43|Female, Male |AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White |
| 120417.007|kc       |King County |2016-2020 |   0|Female, Male |AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White |

The essential columns of interest are `pop` and `age`, so let's drop the other columns.


``` r
population <- population[, .(age, pop)]
head(population)
```


| age|        pop|
|---:|----------:|
|  93|   8293.012|
|  86|  22562.026|
|  68|  90935.031|
|  33| 191097.948|
|  43| 152469.995|
|   0| 120417.007|

Since we are interested in strata (i.e., `intent`), we will need a complete set of population data for each strata.


``` r
population <- rbindlist(lapply(X = 1:length(unique(deaths$intent)),
                               FUN = function(X){
                                 temp <- copy(population)[, intent := unique(deaths$intent)[X]]
                                 }))
population[, .N, intent] # confirm that have 101 rows per intent
```


|intent                 |   N|
|:----------------------|---:|
|Homicide               | 101|
|Legal intervention/war | 101|
|Suicide                | 101|
|Undetermined           | 101|
|Unintentional          | 101|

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


| age|intent        | count|    pop|
|---:|:-------------|-----:|------:|
|  55|Unintentional |    10| 137420|
|  56|Unintentional |    12| 135726|
|  61|Unintentional |    12| 124202|
|  62|Unintentional |    12| 121765|
|  63|Unintentional |    13| 117825|
|  64|Unintentional |    14| 109608|

### STEP 4: Use [rads::age_standardize()](https://github.com/PHSKC-APDE/rads/wiki/age_standardize)

The documentation tells us that `rads::age_standardize` needs a data set with either an `age` or `agecat` column. Since we have the former, we are good to go as long as we choose the correct reference population. Typing `list_ref_pop` will show you all the available reference populations, however we already know that that DOH uses the 2000 US standard population with 11 age groups, so we can plug that into the function.


``` r
est <- age_standardize(ph.data = deaths,
                       ref.popname = "2000 U.S. Std Population (11 age groups)",
                       collapse = T,
                       my.count = 'count',
                       my.pop = 'pop',
                       per = 100000,
                       conf.level = 0.95, 
                       group_by = 'intent')
head(est)
```


|intent                 | count|      pop| crude.rate| crude.lci| crude.uci| adj.rate| adj.lci| adj.uci|reference_pop                            |
|:----------------------|-----:|--------:|----------:|---------:|---------:|--------:|-------:|-------:|:----------------------------------------|
|Homicide               |     0| 10953758|       0.00|      0.00|      0.03|     0.00|    0.00|    0.04|2000 U.S. Std Population (11 age groups) |
|Legal intervention/war |     0| 10953758|       0.00|      0.00|      0.03|     0.00|    0.00|    0.04|2000 U.S. Std Population (11 age groups) |
|Suicide                |    71| 10953758|       0.65|      0.51|      0.82|     0.62|    0.48|    0.79|2000 U.S. Std Population (11 age groups) |
|Undetermined           |     9| 10953758|       0.08|      0.04|      0.16|     0.08|    0.04|    0.15|2000 U.S. Std Population (11 age groups) |
|Unintentional          |  1220| 10953758|      11.14|     10.52|     11.78|    11.01|   10.39|   11.65|2000 U.S. Std Population (11 age groups) |

Here we see that the King County **crude** and **adjusted** fall death rates can differ substantially (e.g., Unintentional) or slightly (e.g., Undetermined). 

# The four steps: example 2

In this example we will calculate the adjusted rate of deaths from any cause by King County Regions in 2019. Because Regions are not baked into the death data, we will have to crosswalk from HRAs to Regions.

### STEP 1: Create a summary **table of event counts**


``` r
deaths <- get_data_death(cols = c('chi_age', 
                                  'chi_year',
                                  'apde_geo_hra2010_short', 
                                  'underlying_cod_code'), 
                               year = c(2019), 
                               kingco = T)
```

Now let's crosswalk from King County HRAs to Regions using `rads::get_walk()`.


``` r
xwalk <- rads::get_xwalk(geo1 = 'region10', geo2 = 'hra10')

deaths <- merge(deaths, xwalk, 
                by.x = "apde_geo_hra2010_short", by.y = "hra10", 
                all.x = T, all.y = F)

deaths <- deaths[, .(age = chi_age, underlying_cod_code, Region = region10)]

nrow(deaths[is.na(Region)]) # rows with missing Region information
```

```
## [1] 332
```


``` r
head(deaths)
```


| age|underlying_cod_code |Region |
|---:|:-------------------|:------|
|  65|K700                |NA     |
|  53|I250                |NA     |
|  81|I469                |NA     |
|  71|C220                |NA     |
|  65|I250                |NA     |
|  83|I350                |NA     |

As you can see, there are few rows where the death data are missing a Region (due to a missing HRA). For simplicity sake, let's drop these rows.


``` r
deaths <- deaths[!is.na(Region)]
```

Remember that step 1 is supposed to create a **summary** table. So, let's collapse/aggregate/sum the data to get the count of deaths by age and region:


``` r
deaths <- deaths[, .(count = .N), .(age, Region)]
head(deaths)
```


| age|Region | count|
|---:|:------|-----:|
|  66|South  |    93|
|  72|South  |   124|
|  84|South  |   143|
|  92|South  |   116|
|  63|South  |    77|
|  62|South  |    80|

Finally, let's take a peak at the number of deaths by region:


``` r
deaths[, sum(count), Region]
```


|Region  |   V1|
|:-------|----:|
|South   | 5236|
|Seattle | 3991|
|East    | 2857|
|North   | 1107|

This table of deaths by region shows that the number of deaths in South King County is five times higher than those in North King County (5236 vs. 1107). Does that mean the death *rates* in South King County are five times higher than those in North King County? Let's get the corresponding population data and find out.

### STEP 2: Create a table of **population denominators**

We again use [rads::get_population()](https://github.com/PHSKC-APDE/rads/wiki/get_population) to the necessary population data


``` r
population <- rads::get_population(years = c(2019), 
                                   geo_type = 'region', 
                                   group_by = c('ages', 'geo_id'))
head(population)
```


|       pop|geo_type |geo_id  |year | age|gender       |race_eth                                                 |geo_id_code |
|---------:|:--------|:-------|:----|---:|:------------|:--------------------------------------------------------|:-----------|
|  5815.064|region   |Seattle |2019 |  68|Female, Male |AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White |3           |
|  4732.365|region   |Seattle |2019 |  72|Female, Male |AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White |3           |
|  1656.578|region   |North   |2019 |  54|Female, Male |AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White |2           |
| 10635.491|region   |South   |2019 |  59|Female, Male |AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White |4           |
|  5671.178|region   |Seattle |2019 |   7|Female, Male |AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White |3           |
|  8039.199|region   |East    |2019 |  14|Female, Male |AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White |1           |

The key columns of interest are `pop`, `geo_id` (which has our regions), and `age`. The other columns are all constants, so let's just keep what we need.


``` r
population <- population[, .(Region = geo_id, age, pop)]
head(population)
```


|Region  | age|       pop|
|:-------|---:|---------:|
|Seattle |  68|  5815.064|
|Seattle |  72|  4732.365|
|North   |  54|  1656.578|
|South   |  59| 10635.491|
|Seattle |   7|  5671.178|
|East    |  14|  8039.199|

Note that, unlike in the example above, we already have a complete population data set (ages 0 to 100) for each strata.


``` r
population[, .N, Region]
```


|Region  |   N|
|:-------|---:|
|Seattle | 101|
|North   | 101|
|South   | 101|
|East    | 101|

### STEP 3: **Merge** the denominators onto the numerators

Just do it!


``` r
deaths <- merge(deaths, 
                population, 
                by = c('Region', 'age'), 
                all.x = F, 
                all.y = T) 
deaths[is.na(count), count := 0] # set rows with zero counts to zero
head(deaths)
```


|Region | age| count|      pop|
|:------|---:|-----:|--------:|
|East   |   0|    16| 5924.609|
|East   |   1|     1| 6174.177|
|East   |   2|     0| 6575.404|
|East   |   3|     2| 6817.710|
|East   |   4|     1| 7254.605|
|East   |   5|     0| 7457.104|

### STEP 4: Use [rads::age_standardize()](https://github.com/PHSKC-APDE/rads/wiki/age_standardize)


``` r
est <- age_standardize(ph.data = deaths,
                       ref.popname = "2000 U.S. Std Population (11 age groups)",
                       collapse = T,
                       my.count = 'count',
                       my.pop = 'pop',
                       per = 100000,
                       conf.level = 0.95, 
                       group_by = 'Region')
head(est)
```


|Region  | count|      pop| crude.rate| crude.lci| crude.uci| adj.rate| adj.lci| adj.uci|reference_pop                            |
|:-------|-----:|--------:|----------:|---------:|---------:|--------:|-------:|-------:|:----------------------------------------|
|East    |  2857| 576908.4|     495.23|    477.23|    513.73|   488.57|  470.67|  507.03|2000 U.S. Std Population (11 age groups) |
|North   |  1107| 134966.9|     820.20|    772.59|    869.98|   650.91|  612.38|  691.62|2000 U.S. Std Population (11 age groups) |
|Seattle |  3991| 728014.1|     548.20|    531.33|    565.48|   565.94|  548.23|  584.19|2000 U.S. Std Population (11 age groups) |
|South   |  5236| 787865.5|     664.58|    646.70|    682.83|   647.17|  629.49|  665.24|2000 U.S. Std Population (11 age groups) |

Here we see that the the **crude rate is lower** in South King County (664.58) compared to North King County (820.2). This flips the relationship we saw with the counts (5236 vs 1107), but does not account for differences in the population structure in the two regions. In contrast, the **adjusted rate is higher** in South King County (647.17) vs. North King County(650.91) .

# Conclusion

We hope this vignettes has convinced you of two things:

1.  Age-adjusted rates are important because they can (sometimes) tell a different story compared to crude rates and counts!
2.  Calculating age-adjusted rates within the PHSKC universe is readily doable if you follow the four basic steps:
    1.  Create a summary table by age and strata of interest

    2.  Create an appropriate matching population table

    3.  Merge the population data onto the summary table

    4.  Use `rads::age_standardize()`

If you've walked through this vignette and more or less understood what's going on, you're in good shape! If you're still confused, please walk through it again and then reach out if you still have questions. Good luck!

-- *`Updated April 16, 2025 (rads v1.3.5)*
