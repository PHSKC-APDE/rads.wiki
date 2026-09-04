# calc()


# Introduction

`calc()` is the analytic workhorse of `rads`. It provides a standardized
method for obtaining most of what we usually want to calculate in public
health practice: means, medians, counts, confidence intervals, standard
errors, relative standard errors (RSE), numerators, denominators, the
number missing, and the proportion missing. `calc()` can be used with
record data (e.g., vital statistics, census, enrollment numbers, etc.)
as well as survey data (e.g.,
[BRFSS](https://www.cdc.gov/brfss/index.html), [ACS
PUMS](https://github.com/PHSKC-APDE/svy_acs), etc.).

`calc()` provides a unified interface built on top of common R packages,
including `data.table`, which can make it faster than implementing
custom functions with base R or dplyr in some cases. This makes it a
convenient and efficient option, allowing staff to use consistent syntax
across different data sources. While all `calc()` functionality could be
achieved with other packages directly, the primary benefit is
standardization and ease of use—even if some specialized packages might
occasionally offer more efficient implementations for specific analyses.

This vignette will provide some examples to introduce the `calc()`
function by walking through basic analyses with vital statistics (birth
data) and survey data (ACS PUMS). To get the most out of this vignette,
we recommend that you type each and every bit of code into R. Doing so
will almost definitely help you learn the syntax much faster than just
reading the vignette or copying and pasting the code.

## `calc()` arguments

Arguments are the values that we send to a function when it is called.
The standard arguments for `calc()` are:

1)  `ph.data` \<- the name of the data.table/data.frame or survey object
    that you want to analyze.

2)  `what` \<- a character vector of the variable(s) for which you want
    to calculate the metrics. E.g., `what = c("uninsured")`

3)  `where` \<- think of this as a SQL `WHERE` clause, i.e., a filtering
    or subsetting of data. E.g.,
    `where = ages %in% c(0:17) & gender == "Female"`

4)  `by` \<- a character vector of the variables that you want to
    compute the `what` by, i.e., the cross-tab variable(s). E.g.,
    `by = c("gender")` would stratify results by gender

5)  `metrics` \<- a character vector of the metrics that you want
    returned. E.g., `metrics = c("mean", "rse")`. You can see a complete
    list of available metrics by typing `metrics()` and get detailed
    descriptions of what each metric means by typing `?metrics()`.

6)  `per` \<- an integer, which is the denominator when `rate` is
    selected as a metric. Metrics will be multiplied by this value.
    E.g., `per = 1000`. **NOTE** this is just a scalar. At present this
    does not calculate a true rate (i.e., the relevant population
    denominator is not used).

7)  `win` \<- an integer, which is the number of consecutive units of
    time (e.g., years, months, etc.) over which the metrics will be
    calculated, i.e., the ‘window’ for a rolling average, sum, etc. E.g.
    `win = 5` will perform calculations over every 5 time unit window.
    Used in conjunction with the `time_var` argument.

8)  `time_var` \<- a character, which is the name of the time variable
    in the dataset. Used in combination with the `win` argument to
    generate time windowed calculations.

9)  `fancy_time` \<- a logical (i.e., `T` or `F`) flag. If TRUE, a
    record of the specific years going into the data is returned. If
    FALSE, just a simple range. For example, if your actual years were
    `c(2015, 2017, 2019:2021)`, `fancy_time = T` would return *2015,
    2017, 2019-2021* whereas `fancy_time = F` would return *2015-2021*.

10) `proportion` \<- a logical (i.e., `T` or `F`) flag determining
    whether the metrics should be calculated as a proportion. Currently
    only relevant for survey data.

11) `ci` \<- a numeric value between 0 & 1 for the confidence level
    returned in the estimates. E.g., 0.95 == 95% confidence interval

12) `verbose` \<- a logical used to toggle on/off printed warnings

There is no need to specify all of the arguments listed above. As you
can see in the following example, the `calc` function simply needs a
specified dataset (i.e., `ph.data`) and at least one `what` variable to
return an intelligible result.

``` r
library(rads)
library(data.table)
data(mtcars)
my.est <- calc(ph.data = mtcars, 
               what = c("mpg"))
print(my.est)
```

| variable |     mean | numerator | denominator | level |  mean_se | mean_lower | mean_upper |
|:---------|---------:|----------:|------------:|:------|---------:|-----------:|-----------:|
| mpg      | 20.09062 |     642.9 |          32 | NA    | 1.065424 |   18.00243 |   22.17882 |

# Example vital statistics analyses

**First, get birth data **

``` r
birth <- rads.data::synthetic_birth
birth <- birth[, .(year, sex, race, preterm, birth_weight_grams)]
birth <- birth[year %in% 2019:2023]
```

**Mean (proportion) for a binary variable over multiple years**

``` r
my.est <- calc(ph.data = birth, 
               what = "preterm", 
               metrics = c("mean", "rse", "numerator", "denominator"), 
               time_var = "year")
print(my.est)
```

| year | variable | mean | numerator | denominator | level | mean_se | mean_lower | mean_upper | rse |
|:---|:---|---:|---:|---:|:---|---:|---:|---:|---:|
| 2019-2023 | preterm | 0.1023999 | 7629 | 74502 | NA | 0.0011107 | 0.1002434 | 0.1045975 | 1.084702 |

**Mean (proportion) for a binary over multiple years – `where` the
newborn is male**

``` r
my.est <- calc(ph.data = birth, 
               what = "preterm", 
               where = sex == "Male",
               metrics = c("mean", "rse", "numerator", "denominator"), 
               time_var = "year")
print(my.est)
```

| year | variable | mean | numerator | denominator | level | mean_se | mean_lower | mean_upper | rse |
|:---|:---|---:|---:|---:|:---|---:|---:|---:|---:|
| 2019-2023 | preterm | 0.1043062 | 3987 | 38224 | NA | 0.0015634 | 0.1012817 | 0.1074102 | 1.498864 |

**Mean (proportion) for a binary over multiple years – `where` newborn
is male born to a Hispanic mother**

``` r
my.est <- calc(ph.data = birth, 
               what = "preterm", 
               where = sex == "Male" & race == "Hispanic",
               metrics = c("mean", "rse", "numerator", "denominator"), 
               time_var = "year")
print(my.est)
```

| year | variable | mean | numerator | denominator | level | mean_se | mean_lower | mean_upper | rse |
|:---|:---|---:|---:|---:|:---|---:|---:|---:|---:|
| 2019-2023 | preterm | 0.104103 | 647 | 6215 | NA | 0.0038741 | 0.0967534 | 0.1119417 | 3.721447 |

**Mean (proportion) for a binary over individual years**

***Note!** You cannot use the same variable name for both the `time_var`
and `by` arguments. So, make a copy of the time variable first.*

``` r
birth[, calyear := year]

my.est <- calc(ph.data = birth, 
               what = "preterm", 
               metrics = c("mean", "rse", "numerator", "denominator"), 
               time_var = "year", 
               by = "calyear")
print(my.est)
```

| calyear | year | variable | mean | numerator | denominator | level | mean_se | mean_lower | mean_upper | rse |
|---:|:---|:---|---:|---:|---:|:---|---:|---:|---:|---:|
| 2019 | 2019 | preterm | 0.1022936 | 1561 | 15260 | NA | 0.0024532 | 0.0975853 | 0.1072021 | 2.398170 |
| 2020 | 2020 | preterm | 0.1032785 | 1531 | 14824 | NA | 0.0024996 | 0.0984819 | 0.1082806 | 2.420226 |
| 2021 | 2021 | preterm | 0.1020355 | 1554 | 15230 | NA | 0.0024528 | 0.0973280 | 0.1069436 | 2.403911 |
| 2022 | 2022 | preterm | 0.1028945 | 1525 | 14821 | NA | 0.0024957 | 0.0981057 | 0.1078892 | 2.425501 |
| 2023 | 2023 | preterm | 0.1014826 | 1458 | 14367 | NA | 0.0025194 | 0.0966509 | 0.1065273 | 2.482559 |

**Mean (proportion) for a binary over windowed years**

``` r
my.est <- calc(ph.data = birth, 
               what = "preterm", 
               metrics = c("mean", "rse", "numerator", "denominator"), 
               time_var = "year", 
               win = 3)
print(my.est)
```

| year | variable | mean | numerator | denominator | level | mean_se | mean_lower | mean_upper | rse |
|:---|:---|---:|---:|---:|:---|---:|---:|---:|---:|
| 2019-2021 | preterm | 0.1025290 | 4646 | 45314 | NA | 0.0014250 | 0.0997697 | 0.1053558 | 1.389874 |
| 2020-2022 | preterm | 0.1027298 | 4610 | 44875 | NA | 0.0014332 | 0.0999547 | 0.1055729 | 1.395134 |
| 2021-2023 | preterm | 0.1021433 | 4537 | 44418 | NA | 0.0014369 | 0.0993613 | 0.1049941 | 1.406773 |

**Mean for a continuous variable over windowed years**

``` r
my.est <- calc(ph.data = birth, 
               what = c("birth_weight_grams"), 
               metrics = c("mean", "rse"), 
               time_var = "year", 
               win = 3)
print(my.est)
```

| year | variable | mean | level | mean_se | mean_lower | mean_upper | rse |
|:---|:---|---:|:---|---:|---:|---:|---:|
| 2019-2021 | birth_weight_grams | 3345.307 | NA | 2.717027 | 3339.981 | 3350.632 | 0.0812191 |
| 2020-2022 | birth_weight_grams | 3346.912 | NA | 2.748121 | 3341.526 | 3352.299 | 0.0821091 |
| 2021-2023 | birth_weight_grams | 3346.410 | NA | 2.752388 | 3341.016 | 3351.805 | 0.0822490 |

**Mean for a continuous in 2019, by mother’s race and child’s sex**

``` r
my.est <- calc(ph.data = birth, 
               what = c("birth_weight_grams"), 
               where = year == 2019,
               metrics = c("mean", "rse"), 
               by = c("race", "sex"))
print(my.est)
```

| race | sex | variable | mean | level | mean_se | mean_lower | mean_upper | rse |
|:---|:---|:---|---:|:---|---:|---:|---:|---:|
| AIAN | Female | birth_weight_grams | 3269.475 | NA | 60.892461 | 3150.128 | 3388.822 | 1.8624536 |
| AIAN | Male | birth_weight_grams | 3380.993 | NA | 54.559898 | 3274.057 | 3487.928 | 1.6137243 |
| Asian | Female | birth_weight_grams | 3383.983 | NA | 33.776052 | 3317.784 | 3450.183 | 0.9981152 |
| Asian | Male | birth_weight_grams | 3329.078 | NA | 36.317813 | 3257.897 | 3400.260 | 1.0909270 |
| Black | Female | birth_weight_grams | 3331.689 | NA | 36.336252 | 3260.471 | 3402.906 | 1.0906257 |
| Black | Male | birth_weight_grams | 3379.630 | NA | 34.253748 | 3312.494 | 3446.766 | 1.0135355 |
| Hispanic | Female | birth_weight_grams | 3327.990 | NA | 16.178693 | 3296.281 | 3359.700 | 0.4861400 |
| Hispanic | Male | birth_weight_grams | 3355.595 | NA | 16.081810 | 3324.075 | 3387.115 | 0.4792536 |
| Multiple | Female | birth_weight_grams | 3379.754 | NA | 24.617723 | 3331.504 | 3428.003 | 0.7283881 |
| Multiple | Male | birth_weight_grams | 3337.403 | NA | 27.550966 | 3283.404 | 3391.402 | 0.8255212 |
| NHPI | Female | birth_weight_grams | 3404.846 | NA | 46.260632 | 3314.177 | 3495.515 | 1.3586703 |
| NHPI | Male | birth_weight_grams | 3317.074 | NA | 70.271606 | 3179.345 | 3454.804 | 2.1184814 |
| White | Female | birth_weight_grams | 3332.543 | NA | 8.092785 | 3316.681 | 3348.404 | 0.2428411 |
| White | Male | birth_weight_grams | 3351.883 | NA | 7.778717 | 3336.637 | 3367.129 | 0.2320701 |

**Proportion of 2019-2021 births among each racial group**

`calc()` doesn’t know how to calculate metrics for a character, so we
first need to change `race` to a factor:

``` r
birth[, race := as.factor(race)]
```

Now we can continue with our calculations:

``` r
my.est <- calc(ph.data = birth, 
               what = c("race"), 
               where = year %in% 2019:2021,
               metrics = c("mean", "rse", "obs", "numerator", "denominator"))
print(my.est)
```

| level | variable | denominator | obs | mean | mean_se | mean_lower | mean_upper | numerator | rse |
|:---|:---|---:|---:|---:|---:|---:|---:|---:|---:|
| AIAN | race | 45598 | 45598 | 0.0157463 | 0.0005830 | 0.0146438 | 0.0169304 | 718 | 3.7025085 |
| Asian | race | 45598 | 45598 | 0.0315365 | 0.0008184 | 0.0299714 | 0.0331804 | 1438 | 2.5951768 |
| Black | race | 45598 | 45598 | 0.0314707 | 0.0008176 | 0.0299073 | 0.0331130 | 1435 | 2.5979764 |
| Hispanic | race | 45598 | 45598 | 0.1636256 | 0.0017324 | 0.1602585 | 0.1670494 | 7461 | 1.0587821 |
| Multiple | race | 45598 | 45598 | 0.0568227 | 0.0010841 | 0.0547349 | 0.0589851 | 2591 | 1.9079533 |
| NHPI | race | 45598 | 45598 | 0.0127637 | 0.0005257 | 0.0117737 | 0.0138359 | 582 | 4.1186399 |
| White | race | 45598 | 45598 | 0.6880346 | 0.0021697 | 0.6837665 | 0.6922710 | 31373 | 0.3153407 |

**2019-2021 rate per 100k of births among each racial group**

``` r
my.est <- calc(ph.data = birth, 
               what = c("race"), 
               where = year %in% 2019:2023,
               metrics = c("obs", "numerator", "denominator", "rate"), 
               per = 100000)
print(my.est)
```

| level | variable | denominator | obs | numerator | rate | rate_se | rate_lower | rate_upper | rate_per |
|:---|:---|---:|---:|---:|---:|---:|---:|---:|---:|
| AIAN | race | 74959 | 74959 | 1183 | 1578.196 | 45.52156 | 1491.425 | 1669.930 | 1e+05 |
| Asian | race | 74959 | 74959 | 2339 | 3120.372 | 63.50537 | 2998.287 | 3247.262 | 1e+05 |
| Black | race | 74959 | 74959 | 2358 | 3145.720 | 63.75444 | 3023.145 | 3273.096 | 1e+05 |
| Hispanic | race | 74959 | 74959 | 12131 | 16183.514 | 134.52164 | 15921.592 | 16448.901 | 1e+05 |
| Multiple | race | 74959 | 74959 | 4272 | 5699.116 | 84.67450 | 5535.417 | 5867.355 | 1e+05 |
| NHPI | race | 74959 | 74959 | 954 | 1272.696 | 40.94227 | 1194.911 | 1355.474 | 1e+05 |
| White | race | 74959 | 74959 | 51722 | 69000.387 | 168.92538 | 68668.335 | 69330.492 | 1e+05 |

**Number and proportion of missing gender by year**

``` r
my.est <- calc(ph.data = birth, 
               what = c("sex"), 
               where = year %in% 2019:2023,
               metrics = c("obs", "missing", "missing.prop"), 
               by = "year")
print(my.est)
```

| year | variable |   obs | missing | missing.prop | level |
|-----:|:---------|------:|--------:|-------------:|:------|
| 2019 | sex      | 15368 |       0 |            0 | NA    |
| 2020 | sex      | 14911 |       0 |            0 | NA    |
| 2021 | sex      | 15319 |       0 |            0 | NA    |
| 2022 | sex      | 14905 |       0 |            0 | NA    |
| 2023 | sex      | 14456 |       0 |            0 | NA    |

# Example survey analyses

Survey data must be ‘set’ to use the proper survey design. In this case,
PUMS data will use replicate weights as specified by the Census Bureau.

``` r
mysurvey <- rads.data::synthetic_survey

mysurvey <- survey::svrepdesign(
  data = mysurvey, 
  weights = ~pwgtp,
  repweights = mysurvey[, grep("pwgtp[0-9]+", names(mysurvey),value = TRUE), with = FALSE], 
  type = "JK1",
  combined.weights = TRUE, 
  scale = 4/80, 
  rscales = rep(1, 80), mse = TRUE)
```

Setting it as a `dtsurvey` object will allow us to manipulate the survey
object with `data.table` syntax and will play nicely with
`rads::calc()`.

``` r
mysurvey <- dtsurvey::dtrepsurvey(mysurvey)
```

Checking the class of mysurvey you can see that it is both a
`data.table` and a `dtrepsurvey` object.

``` r
class(mysurvey)
```

    [1] "dtrepsurvey" "dtsurvey"    "data.table"  "data.frame" 

**Let’s get on the same page re: the meaning of the columns output by
`calc()` when analyzing survey data**

First, create a simple tabulation of the proportion of females and males
among adults (age 18+).

``` r
my.est <- calc(ph.data = mysurvey,
               what = "sex",
               metrics = c('mean', 'numerator', 'denominator', 'obs', 'total'),
               proportion = T,
               where = agep >= 18)
print(my.est)
```

| level | variable | denominator | obs | mean | mean_se | mean_lower | mean_upper | total | total_se | total_lower | total_upper | numerator |
|:---|:---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Female | sex | 86420 | 86420 | 0.4944895 | 0.0003478 | 0.4937972 | 0.4951817 | 910811 | 721.7422 | 909374.4 | 912247.6 | 43823 |
| Male | sex | 86420 | 86420 | 0.5055105 | 0.0003478 | 0.5048183 | 0.5062028 | 931111 | 817.0343 | 929484.7 | 932737.3 | 42597 |

- `mean`: The proportion of the total population (i.e., adults) that are
  female or male
- `total`: The survey weighted population of female and male residents
  among adults
- `numerator`: The number of rows with people who are female or male,
  compare to `nrow(mysurvey[sex %in% c('Female', 'Male')])`
- `denominator`: The number of rows in the dataset where the ‘what’
  variable can be assessed because it is not missing, compare to
  `nrow(mysurvey[!is.na(sex)])`
- `obs`: The number of rows in the dataset after filtering by the
  ‘where’ argument.

To highlight the difference between `denominator` and `obs`, in this
next example we introduce 100 missing values to our ‘what’ variable
(`sex`), thereby lowering the denominator by 100 but leaving the obs the
same as above.

``` r
mysurvey2 <- copy(mysurvey)
mysurvey2 <- mysurvey2[agep > 18, sex := fifelse(.I <= 100, NA, sex)]
my.est <- calc(ph.data = mysurvey2,
               what = "sex",
               metrics = c('numerator', 'denominator', 'obs'),
               where = agep >= 18)
print(my.est[, .(level, numerator, denominator, obs)])
```

| level  | numerator | denominator |   obs |
|:-------|----------:|------------:|------:|
| NA     |       100 |       86320 | 86420 |
| Male   |     42549 |       86320 | 86420 |
| Female |     43771 |       86320 | 86420 |

As expected, the `obs` value is the same as in table test1 above
(86,420), but the `denominator` value decreased by 100 to 86,320.

**Mean (proportion) of respondents who commute by public transportation
or by driving – stratified by sex**

``` r
my.est <- calc(ph.data = mysurvey, 
               what = c("pubtran", "drive"), 
               metrics = c("mean", "rse"), 
               proportion = T, 
               by = "sex")
print(my.est)
```

| sex    | variable |      mean | level |   mean_se | mean_lower | mean_upper |       rse |
|:-------|:---------|----------:|:------|----------:|-----------:|-----------:|----------:|
| Male   | pubtran  | 0.0656669 | NA    | 0.0018676 |  0.0620460 |  0.0694835 | 2.8439812 |
| Female | pubtran  | 0.0700513 | NA    | 0.0020075 |  0.0661594 |  0.0741539 | 2.8656892 |
| Male   | drive    | 0.5126733 | NA    | 0.0033857 |  0.5059324 |  0.5194096 | 0.6947459 |
| Female | drive    | 0.4892473 | NA    | 0.0037613 |  0.4817636 |  0.4967358 | 0.7687934 |

**Proportion in six age groups, by disability status**

``` r
my.est <- calc(ph.data = mysurvey, 
               what = c("age6"), 
               metrics = c("mean", "rse"), 
               proportion = F, 
               by = "disability")
print(my.est)
```

| disability | variable | mean | mean_se | mean_lower | mean_upper | level | rse |
|:---|:---|---:|---:|---:|---:|:---|---:|
| Without a disability | age6 | 0.0820569 | 0.0004563 | 0.0811487 | 0.0829651 | 18-24 | 0.5560514 |
| Without a disability | age6 | 0.3594046 | 0.0006902 | 0.3580308 | 0.3607783 | 25-44 | 0.1920324 |
| Without a disability | age6 | 0.2414334 | 0.0006367 | 0.2401660 | 0.2427008 | 45-64 | 0.2637319 |
| Without a disability | age6 | 0.0736700 | 0.0004774 | 0.0727198 | 0.0746203 | 65-74 | 0.6480282 |
| Without a disability | age6 | 0.0332531 | 0.0004629 | 0.0323317 | 0.0341746 | 75+ | 1.3921503 |
| Without a disability | age6 | 0.2101820 | 0.0004637 | 0.2092590 | 0.2111051 | \<18 | 0.2206382 |
| With a disability | age6 | 0.0660670 | 0.0033008 | 0.0594968 | 0.0726371 | 18-24 | 4.9961952 |
| With a disability | age6 | 0.2127545 | 0.0048360 | 0.2031286 | 0.2223804 | 25-44 | 2.2730537 |
| With a disability | age6 | 0.2353718 | 0.0050311 | 0.2253577 | 0.2453860 | 45-64 | 2.1375086 |
| With a disability | age6 | 0.1669897 | 0.0040477 | 0.1589330 | 0.1750464 | 65-74 | 2.4239148 |
| With a disability | age6 | 0.2556036 | 0.0045807 | 0.2464858 | 0.2647213 | 75+ | 1.7921294 |
| With a disability | age6 | 0.0632134 | 0.0033596 | 0.0565262 | 0.0699006 | \<18 | 5.3147604 |

**Mean & median age of adults, by disability status**

``` r
my.est <- calc(ph.data = mysurvey,
               what = c("agep"),
               where = agep >= 18,
               metrics = c("mean", "median", "rse"),
               by = "disability")[]
print(my.est)
```

| disability | variable | mean | median | level | mean_se | mean_lower | mean_upper | rse |
|:---|:---|---:|---:|:---|---:|---:|---:|---:|
| Without a disability | agep | 44.03171 | 44 | NA | 0.0341314 | 43.96377 | 44.09965 | 0.0775156 |
| With a disability | agep | 58.47980 | 65 | NA | 0.2682299 | 57.94590 | 59.01370 | 0.4586709 |

# Example analyses with non-standard data

In the examples above we used standard public health data (birth vital
statistics and the Census Bureau’s ACS survey). However, since `calc()`
is a generalized function, you can use it with nearly any dataset, as
long as it is a data.frame, a data.table, or a survey object. To
demonstrate this, we will use `calc()` with synthetic data that we will
generate below.

**Create the dataset**

``` r
library(data.table)
set.seed(98121) 

mydt <- data.table(
  school = as.factor(sample(c("Alpha", "Beta", "Gamma", "Delta"), 2000, replace = T)),
  grades = as.factor(sample(c("A", "B", "C", "D"), 2000, replace = T)), 
  year = sample(2016:2021, 2000, replace = T))

head(mydt)
```

| school | grades | year |
|:-------|:-------|-----:|
| Alpha  | A      | 2017 |
| Delta  | B      | 2019 |
| Gamma  | C      | 2017 |
| Beta   | A      | 2016 |
| Delta  | C      | 2018 |
| Alpha  | D      | 2019 |

We see that we created a dataset of 2000 rows with grades in four
schools between 2016 and 2021.

**Calculate the proportion of A’s and B’s in the Alpha and Beta
schools**

``` r
grades.distribution <- calc(
  ph.data = mydt, 
  where = school %in% c("Alpha", "Beta"), 
  what = "grades", 
  by = "school", 
  time_var = "year", 
  metrics = c("mean"), proportion = F)

print(grades.distribution[level %in% c("A", "B")])
```

| school | year      | variable |      mean |   mean_se | mean_lower | mean_upper | level |
|:-------|:----------|:---------|----------:|----------:|-----------:|-----------:|:------|
| Alpha  | 2016-2021 | grades   | 0.2857143 | 0.0202844 |  0.2477598 |  0.3269560 | A     |
| Alpha  | 2016-2021 | grades   | 0.2555332 | 0.0195842 |  0.2191639 |  0.2956526 | B     |
| Beta   | 2016-2021 | grades   | 0.2484725 | 0.0195215 |  0.2123012 |  0.2885490 | A     |
| Beta   | 2016-2021 | grades   | 0.2566191 | 0.0197311 |  0.2199795 |  0.2970375 | B     |

These results show that the Alpha School has a higher proportion of A’s
(0.286 vs 0.248) and a similar proportion of B’s (0.256 vs 0.257).

**Wait! We forgot the survey weights!**

A colleague just reminded you that you forgot to add the survey weights.
Let’s add weights and survey set the data.

``` r
# create weights
set.seed(98121)
mydt[, mywghts := sample(50:1300, 2000, replace = T)]

# survey set the data
# This uses the dtsurvey package
# similar logic applies for survey and srvyr package
mysvy <-dtsurvey::dtsurvey(data.table(mydt), weight = 'mywghts')
```

**Using the survey information, again calculate the proportion of A’s
and B’s in the Alpha and Beta schools**

``` r
grades.distribution2 <- calc(
  ph.data = mysvy, 
  what = "grades", 
  where = school %in% c("Alpha", "Beta"), 
  by = "school", 
  time_var = "year", 
  metrics = c("mean"), proportion = FALSE)

print(grades.distribution2[level %in% c("A", "B")])
```

| school | year      | variable |      mean |   mean_se | mean_lower | mean_upper | level |
|:-------|:----------|:---------|----------:|----------:|-----------:|-----------:|:------|
| Alpha  | 2016-2021 | grades   | 0.2819952 | 0.0228060 |  0.2371869 |  0.3268036 | A     |
| Alpha  | 2016-2021 | grades   | 0.2460211 | 0.0215780 |  0.2036254 |  0.2884167 | B     |
| Beta   | 2016-2021 | grades   | 0.2361366 | 0.0214262 |  0.1940380 |  0.2782351 | A     |
| Beta   | 2016-2021 | grades   | 0.2685865 | 0.0229556 |  0.2234831 |  0.3136900 | B     |

You’ll note that using the survey design caused small changes in the
results. For example, the proportion of A’s in the Alpha school changed
from 0.286 to 0.282.

# Example analyses with resampled data/multiple imputation

There may be a few instances where you want to compute some metrics
using (multiple) imputed data. `calc` can work with these sorts of
situations.

The following code creates a fake survey of 100 people and then creates
10 different iterations of the survey with differing values of `impvar`
(to represent the imputed variable).

``` r
# Create some fake data
library('data.table')
base = data.table::data.table(id = 1:100, 
                              bin = sample(0:1, 100, T), 
                              psu = sample(1:3, 100, T), 
                              weight = runif(100, 0,2))
base = dtsurvey::dtsurvey(base, psu = 'psu', weight = 'weight')

# create a list tables with imputed values
mi_data = lapply(1:10, function(i){
  r = data.table::copy(base)[, impvar := sample(1:3, 100, T)]
})
```

To use the imputation version of calc, the ph.data argument must be an
`imputationList` object. You can turn your list of plausible datasets
into an `imputationList` via the `mitools::imputationList` function. You
may need to install the `mitools` package for this to work.

``` r
mi_data = mitools::imputationList(mi_data)
class(mi_data)
```

    [1] "imputationList"

Now that `mi_data` is the right type/class of object, you can pass it to
the `calc` function as you would any other dataset. The slight exception
is that the metrics argument must be explicitly specified. For fun, a
version of the results from one imputation is also computed.

**Results using MI combining methods**

``` r
withmi = calc(ph.data = mi_data, 
              what = 'bin', 
              by = 'impvar', 
              metrics = 'mean', 
              proportion = T)
print(withmi)
```

| impvar | variable |      mean |   mean_se | mean_lower | mean_upper |
|-------:|:---------|----------:|----------:|-----------:|-----------:|
|      1 | bin      | 0.5051381 | 0.1390337 |  0.2071490 |  0.8031272 |
|      2 | bin      | 0.5369530 | 0.1380729 |  0.2437939 |  0.8301120 |
|      3 | bin      | 0.5218571 | 0.1491685 |  0.2154041 |  0.8283100 |

**Results of one iteration**

``` r
nomi = calc(ph.data = mi_data$imputations[[1]], 
            what = 'bin', 
            by = 'impvar')
print(nomi)
```

| impvar | variable |      mean |   mean_se | mean_lower | mean_upper |
|-------:|:---------|----------:|----------:|-----------:|-----------:|
|      1 | bin      | 0.4273156 | 0.0143969 |  0.3668069 |  0.4900802 |
|      2 | bin      | 0.6505122 | 0.0025634 |  0.6394039 |  0.6614595 |
|      3 | bin      | 0.4560479 | 0.0659792 |  0.2107103 |  0.7247450 |

Some additional notes:

1.  If there is no variation (or imputation) in the `what` or `by`
    variables, you should get the same result as doing just one
    iteration.

2.  The `proportion` argument is ignored when `ph.data` is an
    `imputationList` object. This is because the `proportion` argument
    governs what methods are used to create confidence intervals – and
    the special proportion methods are not currently implemented for
    imputed data estimates. As such, you may find confidence intervals
    that are outside the normal \[0-1\] constraints.

# Knowing is half the battle … but only half

You’ve been introduced to `calc()`, but you’ll only become competent at
using it by using it. Try it out with your favorite dataset. Play with
it. Try to break it and, if you’re successful, submit a [GitHub
issue](https://github.com/PHSKC-APDE/rads/issues/new). Enjoy!

– *Updated September 04, 2026 (rads v2.0.0)*
