




## Introduction

This vignette will provide some examples of ways to pull population data into R from the Azure cloud.

The population numbers are estimated by the [WA Office of Financial Management (OFM) population unit](https://ofm.wa.gov/washington-data-research/population-demographics). OFM produces two sets of estimates: (1) [April 1 official population estimates](https://ofm.wa.gov/washington-data-research/population-demographics/population-estimates/april-1-official-population-estimates) for cities and towns and (2) [Small Area Estimates (SAE)](https://ofm.wa.gov/washington-data-research/population-demographics/population-estimates/small-area-estimates-program) for smaller geographies. The `get_population()` function pulls the SAE numbers and, when `round = T`, should be the same as those in [CHAT](https://secureaccess.wa.gov/doh/chat/Entry.mvc).

**NOTE!!** To get the most out of this vignette, we highly recommend that you actually type each and every bit of code into R. Doing so will almost definitely help you learn the syntax much faster than just reading the vignette or copying and pasting the code.

### `get_population` arguments

Arguments are the values that we send to a function when it is called. Generally, typing `args(my_function_of_interest)` will return the possible arguments including any defaults. For example,


``` r
args(get_population)
```

```
## function (kingco = T, years = NA, ages = c(0:100), genders = c("f", 
##     "m"), races = c("aian", "asian", "black", "hispanic", "multiple", 
##     "nhpi", "white"), race_type = c("race_eth"), geo_type = c("kc"), 
##     group_by = NULL, round = FALSE, mykey = "hhsaw", census_vintage = 2020, 
##     geo_vintage = 2020, schema = "ref", table_prefix = "pop_geo_", 
##     return_query = FALSE) 
## NULL
```

The standard arguments for `get_population()` are found in the its help file (`?get_population`), and summarized here for your convenience:

1)  `kingco` \<\< Logical vector of length 1. Identifies whether you want population estimates limited to King County. Only impacts results for geo_type in c('blk', blkgrp', 'lgd', 'scd', 'tract', 'zip'). Default == TRUE.

2)  `years` \<\< Numeric vector. Identifies which year(s) of data should be pulled. Default == 2022.

3)  `ages` \<\< Numeric vector. Identifies which age(s) should be pulled. Default == c(0:100), with 100 being the top coded value for 100:120.

4)  `genders` \<\< Character vector of length 1 or 2. Identifies gender(s) should be pulled. The acceptable values are 'f', 'female', 'm', and 'male'. Default == c('f', 'm').

5)  `races` \<\< Character vector of length 1 to 7. Identifies which race(s) or ethnicity should be pulled. The acceptable values are "aian", "asian", "black", "hispanic", "multiple", "nhpi", and "white". Default == all the possible values.

6)  `race_type` \<\< Character vector of length 1. Identifies whether to pull race data with Hispanic as an ethnicity ("race") or Hispanic as a race ("race_eth"). Default == c("race_eth").

7)  `geo_type` \<\< Character vector of length 1. Identifies the geographic level for which you want population estimates. The acceptable values are: 'blk', 'blkgrp', 'county', 'hra', 'kc', 'lgd' (WA State legislative districts), 'region', 'seattle', 'scd' (school districts), 'tract', and 'zip'. Default == "kc".

8)  `group_by` \<\< Character vector of length 0 to 7. Identifies how you would like the data 'grouped' (i.e., stratified). Valid options are limited to: "years", "ages", "genders", "race", "race_eth", "fips_co", and "geo_id". Default == NULL, i.e., estimates are only grouped / aggregated by geography (e.g. geo_id is always included).

9)  `round` \<\< Logical vector of length 1. Identifies whether or not population estimates should be returned as whole numbers. Default == FALSE.

10) `mykey` \<\< a character vector with the name of the `keyring::` key that provides access to the Health and Human Services Analytic Workspace (HHSAW). If you have never set your keyring before and or do not know what this is referring to, just type `keyring::key_set('hhsaw', username = 'ALastname@kingcounty.gov')` into your R console (making sure to replace the username). The default is 'hhsaw'. Note that it can also take the name of a live database connection.

11) census_vintage \<\< Either 2010 or 2020. Specifies the anchor census of the desired estimates. Default is 2020

12) geo_vintage \<\< Either 2010 or 2020. Specifies the anchor census for geographies. For example, 2020 will return geographies based on 2020 blocks. Default is 2020

13) schema \<\< Unless you are a power user, don't mess with this

14) table_prefix \<\< Unless you are a power user, don't mess with this

15) return_query \<\< logical. Rather than returning results, the query/queries used to fetch the results are provided

There is no need to specify any or all of the arguments listed above. As the following example shows, the default arguments for `get_population` provide the overall most recent year's estimated King County population.


``` r
get_population()[]
```


|     pop|geo_type |geo_id      |year |age   |gender       |race_eth                                                 |
|-------:|:--------|:-----------|:----|:-----|:------------|:--------------------------------------------------------|
| 2347800|kc       |King County |2023 |0-100 |Female, Male |AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White |

## Example analyses

***Note 1**: The use of `head()` below is not necessary. It is a convenience function that displays the first 6 rows of data and was used to keep the output in this vignette tidy.*

***Note 2**: The use of `[]` after get_population() is used to print the output to the console. Typically, you would not print the results but would save them as an object. E.g., `my.pop.est <- get_population()`.*

### Geographic estimates

**WA**


``` r
get_population(geo_type = 'wa', 
               round = TRUE)[]
```


|     pop|geo_type |geo_id           |year |age   |gender       |race_eth                                                 | geo_id_code|
|-------:|:--------|:----------------|:----|:-----|:------------|:--------------------------------------------------------|-----------:|
| 7951150|wa       |Washington State |2023 |0-100 |Female, Male |AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White |          53|

**King County**


``` r
get_population(round = TRUE)[]
```


|     pop|geo_type |geo_id      |year |age   |gender       |race_eth                                                 |
|-------:|:--------|:-----------|:----|:-----|:------------|:--------------------------------------------------------|
| 2347800|kc       |King County |2023 |0-100 |Female, Male |AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White |

**King County Regions**


``` r
get_population(geo_type = c("region"),
               group_by = c("geo_id"),
               round = TRUE)[]
```


|    pop|geo_type |geo_id  |year |age   |gender       |race_eth                                                 |geo_id_code |
|------:|:--------|:-------|:----|:-----|:------------|:--------------------------------------------------------|:-----------|
| 610531|region   |East    |2023 |0-100 |Female, Male |AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White |1           |
| 815949|region   |South   |2023 |0-100 |Female, Male |AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White |4           |
| 779200|region   |Seattle |2023 |0-100 |Female, Male |AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White |3           |
| 142120|region   |North   |2023 |0-100 |Female, Male |AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White |2           |

**King County Regions with `round=FALSE`**

Turn off rounding to get the exact (fractional) number of people estimated.


``` r
rads::get_population(geo_type = 'region', 
                     round = FALSE)[]
```


|      pop|geo_type |geo_id  |year |age   |gender       |race_eth                                                 |geo_id_code |
|--------:|:--------|:-------|:----|:-----|:------------|:--------------------------------------------------------|:-----------|
| 610530.8|region   |East    |2023 |0-100 |Female, Male |AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White |1           |
| 815949.2|region   |South   |2023 |0-100 |Female, Male |AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White |4           |
| 779200.0|region   |Seattle |2023 |0-100 |Female, Male |AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White |3           |
| 142120.0|region   |North   |2023 |0-100 |Female, Male |AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White |2           |

**King County HRAs**


``` r
head(get_population(geo_type = c("hra"), 
                    group_by = c("geo_id"))[])  
```


|      pop|geo_type |geo_id                                                  |year |age   |gender       |race_eth                                                 |geo_id_code |
|--------:|:--------|:-------------------------------------------------------|:----|:-----|:------------|:--------------------------------------------------------|:-----------|
| 40630.78|hra      |Bellevue - Northeast                                    |2023 |0-100 |Female, Male |AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White |40          |
| 40366.91|hra      |Bellevue - Central                                      |2023 |0-100 |Female, Male |AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White |36          |
| 34751.07|hra      |Seattle - South Beacon Hill, Georgetown, and South Park |2023 |0-100 |Female, Male |AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White |30          |
| 32481.40|hra      |Federal Way - North Corridor                            |2023 |0-100 |Female, Male |AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White |7           |
| 58554.37|hra      |Kirkland - South                                        |2023 |0-100 |Female, Male |AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White |51          |
| 43110.00|hra      |Bothell and Woodinville                                 |2023 |0-100 |Female, Male |AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White |60          |

**King County Zip codes**


``` r
head(get_population(geo_type = c("zip"), 
                    group_by = c("geo_id"))[])  
```


|       pop|geo_type |geo_id |year |age   |gender       |race_eth                                                 |
|---------:|:--------|:------|:----|:-----|:------------|:--------------------------------------------------------|
| 27208.473|zip      |98116  |2023 |0-100 |Female, Male |AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White |
| 39147.697|zip      |98002  |2023 |0-100 |Female, Male |AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White |
| 44400.461|zip      |98058  |2023 |0-100 |Female, Male |AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White |
|  7068.869|zip      |98047  |2023 |0-100 |Female, Male |AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White |
| 40468.373|zip      |98004  |2023 |0-100 |Female, Male |AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White |
| 30539.880|zip      |98107  |2023 |0-100 |Female, Male |AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White |


**King County Census Tracts**


``` r
head(get_population(geo_type = c("tract"), 
                    group_by = c("geo_id"), 
                    ages = 18, 
                    census_vintage = 2020, 
                    geo_vintage = 2020)[])  
```


|      pop|geo_type |geo_id      |year |age |gender       |race_eth                                                 |
|--------:|:--------|:-----------|:----|:---|:------------|:--------------------------------------------------------|
| 28.97523|tract    |53033022001 |2023 |18  |Female, Male |AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White |
| 38.43758|tract    |53033032706 |2023 |18  |Female, Male |AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White |
| 45.18529|tract    |53033032222 |2023 |18  |Female, Male |AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White |
| 86.33043|tract    |53033030306 |2023 |18  |Female, Male |AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White |
| 31.13833|tract    |53033025402 |2023 |18  |Female, Male |AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White |
| 68.58064|tract    |53033029406 |2023 |18  |Female, Male |AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White |

**King County Census Block Groups**


``` r
head(get_population(geo_type = c("blkgrp"), 
                    group_by = c("geo_id"), 
                    ages = 18,
                    census_vintage = 2020, 
                    geo_vintage = 2020)[])  
```


|      pop|geo_type |geo_id       |year |age |gender       |race_eth                                                 |
|--------:|:--------|:------------|:----|:---|:------------|:--------------------------------------------------------|
| 46.54465|blkgrp   |530330305032 |2023 |18  |Female, Male |AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White |
| 22.78636|blkgrp   |530330323181 |2023 |18  |Female, Male |AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White |
| 32.22955|blkgrp   |530330302013 |2023 |18  |Female, Male |AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White |
| 21.02796|blkgrp   |530330317092 |2023 |18  |Female, Male |AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White |
| 25.79480|blkgrp   |530330319091 |2023 |18  |Female, Male |AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White |
| 18.57304|blkgrp   |530330117001 |2023 |18  |Female, Male |AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White |

**King County Census Blocks**


``` r
#ages added to make things go faster
head(get_population(geo_type = c("blk"), 
                    group_by = c("geo_id"), 
                    ages = 18, 
                    census_vintage = 2020, 
                    geo_vintage = 2020)[])  
```


|       pop|geo_type |geo_id          |year |age |gender       |race_eth                                                 |
|---------:|:--------|:---------------|:----|:---|:------------|:--------------------------------------------------------|
| 0.2281676|blk      |530330072031015 |2023 |18  |Female, Male |AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White |
| 2.1287912|blk      |530330295081004 |2023 |18  |Female, Male |AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White |
| 0.1382672|blk      |530330219051003 |2023 |18  |Female, Male |AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White |
| 0.6805427|blk      |530330290031009 |2023 |18  |Female, Male |AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White |
| 4.6944051|blk      |530330248002012 |2023 |18  |Female, Male |AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White |
| 3.6707334|blk      |530330024002001 |2023 |18  |Female, Male |AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White |

### Other simple arguments

**King County multiple years combined**


``` r
get_population(years = 2017:2019)[]
```


|     pop|geo_type |geo_id      |year      |age   |gender       |race_eth                                                 |
|-------:|:--------|:-----------|:---------|:-----|:------------|:--------------------------------------------------------|
| 6565125|kc       |King County |2017-2019 |0-100 |Female, Male |AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White |

**King County multiple years stratified**


``` r
get_population(years = 2017:2019, 
               group_by = "years")[]
```


|     pop|geo_type |geo_id      |year |age   |gender       |race_eth                                                 |
|-------:|:--------|:-----------|:----|:-----|:------------|:--------------------------------------------------------|
| 2149910|kc       |King County |2017 |0-100 |Female, Male |AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White |
| 2227755|kc       |King County |2019 |0-100 |Female, Male |AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White |
| 2187460|kc       |King County |2018 |0-100 |Female, Male |AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White |

**King County multiple ages combined**


``` r
get_population(ages = 65:70)[]
```


|      pop|geo_type |geo_id      |year |age   |gender       |race_eth                                                 |
|--------:|:--------|:-----------|:----|:-----|:------------|:--------------------------------------------------------|
| 131879.5|kc       |King County |2023 |65-70 |Female, Male |AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White |

**King County multiple ages stratified**

``` r
get_population(ages = 65:70, group_by = "ages")[]
```


|      pop|geo_type |geo_id      |year | age|gender       |race_eth                                                 |
|--------:|:--------|:-----------|:----|---:|:------------|:--------------------------------------------------------|
| 21284.97|kc       |King County |2023 |  68|Female, Male |AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White |
| 23289.36|kc       |King County |2023 |  66|Female, Male |AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White |
| 24280.91|kc       |King County |2023 |  65|Female, Male |AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White |
| 20455.28|kc       |King County |2023 |  69|Female, Male |AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White |
| 20365.60|kc       |King County |2023 |  70|Female, Male |AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White |
| 22203.41|kc       |King County |2023 |  67|Female, Male |AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White |

**King County female only**


``` r
get_population(genders = "F")[]
```


|     pop|geo_type |geo_id      |year |age   |gender |race_eth                                                 |
|-------:|:--------|:-----------|:----|:-----|:------|:--------------------------------------------------------|
| 1168852|kc       |King County |2023 |0-100 |Female |AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White |

**King County gender stratified**


``` r
get_population(group_by = "genders")[]
```


|     pop|geo_type |geo_id      |year |age   |gender |race_eth                                                 |
|-------:|:--------|:-----------|:----|:-----|:------|:--------------------------------------------------------|
| 1178948|kc       |King County |2023 |0-100 |Male   |AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White |
| 1168852|kc       |King County |2023 |0-100 |Female |AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White |

**King County AIAN (not Hispanic)**


``` r
get_population(races = "aian", 
               race_type = "race_eth")[]
```


|   pop|geo_type |geo_id      |year |age   |gender       |race_eth |
|-----:|:--------|:-----------|:----|:-----|:------------|:--------|
| 11431|kc       |King County |2023 |0-100 |Female, Male |AIAN     |

**King County AIAN (regardless of Hispanic ethnicity)**


``` r
get_population(races = "aian", 
               race_type = "race", 
               group_by = 'race')[]
```


|   pop|geo_type |geo_id      |year |age   |gender       |race |
|-----:|:--------|:-----------|:----|:-----|:------------|:----|
| 26651|kc       |King County |2023 |0-100 |Female, Male |AIAN |


**King County stratified by Hispanic as race**


``` r
get_population(race_type = "race_eth", 
               group_by = "race_eth")[]
```


|        pop|geo_type |geo_id      |year |age   |gender       |race_eth      |
|----------:|:--------|:-----------|:----|:-----|:------------|:-------------|
| 1231286.22|kc       |King County |2023 |0-100 |Female, Male |White         |
|   11431.00|kc       |King County |2023 |0-100 |Female, Male |AIAN          |
|  161306.01|kc       |King County |2023 |0-100 |Female, Male |Multiple race |
|  158298.90|kc       |King County |2023 |0-100 |Female, Male |Black         |
|   21710.99|kc       |King County |2023 |0-100 |Female, Male |NHPI          |
|  266461.97|kc       |King County |2023 |0-100 |Female, Male |Hispanic      |
|  497304.91|kc       |King County |2023 |0-100 |Female, Male |Asian         |

**King County stratified by race (Hispanic as ethnicity)**


``` r
get_population(race_type = "race", 
               group_by = "race")[]
```


|        pop|geo_type |geo_id      |year |age   |gender       |race          |
|----------:|:--------|:-----------|:----|:-----|:------------|:-------------|
| 1387737.22|kc       |King County |2023 |0-100 |Female, Male |White         |
|   26651.00|kc       |King County |2023 |0-100 |Female, Male |AIAN          |
|  238532.00|kc       |King County |2023 |0-100 |Female, Male |Multiple race |
|  167860.89|kc       |King County |2023 |0-100 |Female, Male |Black         |
|   23386.99|kc       |King County |2023 |0-100 |Female, Male |NHPI          |
|  503631.91|kc       |King County |2023 |0-100 |Female, Male |Asian         |

### Complex arguments

**King County regions stratified by year and gender**


``` r
reg_yr_gen <- get_population(geo_type = "region",
                            years = 2017:2019, 
                            group_by = c("geo_id", "years", "genders"))
reg_yr_gen <- reg_yr_gen[, .(region = geo_id, year, gender, pop)]
print(setorder(reg_yr_gen, region, year, gender)[1:12])
```


|region |year |gender |       pop|
|:------|:----|:------|---------:|
|East   |2017 |Female | 277920.69|
|East   |2017 |Male   | 277717.34|
|East   |2018 |Female | 282790.19|
|East   |2018 |Male   | 282817.77|
|East   |2019 |Female | 288268.06|
|East   |2019 |Male   | 288640.38|
|North  |2017 |Female |  66009.97|
|North  |2017 |Male   |  63751.39|
|North  |2018 |Female |  67053.21|
|North  |2018 |Male   |  64812.04|
|North  |2019 |Female |  68616.06|
|North  |2019 |Male   |  66350.83|

**King County regions stratified by year -- Female Hispanic and Asian-NH residents aged 16-25 only -- not rounded**


``` r
get_population(ages = 16:25, 
               genders = "F", 
               years = 2017:2019, 
               races = c("hispanic", "asian"), 
               geo_type = "region", 
               race_type = "race_eth", 
               group_by = c("geo_id", "years", "race_eth"), 
               round = F)[1:12]
```


|        pop|geo_type |geo_id  |year |age   |gender |race_eth |geo_id_code |
|----------:|:--------|:-------|:----|:-----|:------|:--------|:-----------|
|  3301.6953|region   |East    |2019 |16-25 |Female |Hispanic |1           |
|  3132.1682|region   |East    |2018 |16-25 |Female |Hispanic |1           |
|  7696.4881|region   |South   |2017 |16-25 |Female |Asian    |4           |
|  6089.3799|region   |East    |2017 |16-25 |Female |Asian    |1           |
|  1142.1072|region   |North   |2017 |16-25 |Female |Asian    |2           |
|  5515.9492|region   |Seattle |2017 |16-25 |Female |Hispanic |3           |
|  2967.5679|region   |East    |2017 |16-25 |Female |Hispanic |1           |
| 12905.7877|region   |Seattle |2019 |16-25 |Female |Asian    |3           |
| 12301.7398|region   |Seattle |2018 |16-25 |Female |Asian    |3           |
|  1013.2828|region   |North   |2019 |16-25 |Female |Hispanic |2           |
|  7849.7054|region   |South   |2018 |16-25 |Female |Asian    |4           |
|   967.2234|region   |North   |2018 |16-25 |Female |Hispanic |2           |

## 'hispanic' as a `group_by` value

Sometimes a user might want to access population data by Hispanic ethnicity. To get population values by race X ethnicity, users should include 'hispanic' in the `group_by` argument. This option only works in conjunction when `race_type = 'race_eth'`. Several combinations (e.g. adding 'hispanic' to the `races` argument) will not work and will throw some (hopefully) informative errors. Other options (as demonstrated above) will continue to work.


**King County regions stratified by Hispanic/Non-Hispanic**


``` r
# pull in data stratified by race/eth and region
  reg_hisp_nonhisp <- get_population(geo_type = 'region', 
                                     group_by = 'hispanic')
  
  # print select columns 
  reg_hisp_nonhisp <- reg_hisp_nonhisp[, .(region = geo_id, hispanic, pop)]
  print(setorder(reg_hisp_nonhisp, region, hispanic))
```


|region  |hispanic     |       pop|
|:-------|:------------|---------:|
|East    |Hispanic     |  47748.83|
|East    |Not Hispanic | 562781.93|
|North   |Hispanic     |  14433.55|
|North   |Not Hispanic | 127686.45|
|Seattle |Hispanic     |  77899.56|
|Seattle |Not Hispanic | 701300.44|
|South   |Hispanic     | 126380.03|
|South   |Not Hispanic | 689569.21|

**Return all race x Hispanic ethnicity combinations**


``` r
race_x_eth <- get_population(race_type = 'race_eth', 
                             group_by = c('race_eth', 'hispanic'))
race_x_eth <- race_x_eth[, .(year, race_eth, hispanic, pop)]
print(setorder(race_x_eth, race_eth, hispanic))
```


|year |race_eth      |hispanic     |         pop|
|:----|:-------------|:------------|-----------:|
|2023 |AIAN          |Hispanic     |   15219.996|
|2023 |AIAN          |Not Hispanic |   11430.999|
|2023 |Asian         |Hispanic     |    6326.998|
|2023 |Asian         |Not Hispanic |  497304.908|
|2023 |Black         |Hispanic     |    9561.997|
|2023 |Black         |Not Hispanic |  158298.896|
|2023 |Multiple race |Hispanic     |   77225.989|
|2023 |Multiple race |Not Hispanic |  161306.011|
|2023 |NHPI          |Hispanic     |    1676.000|
|2023 |NHPI          |Not Hispanic |   21710.990|
|2023 |White         |Hispanic     |  156450.994|
|2023 |White         |Not Hispanic | 1231286.223|

**Return population of White residents by Hispanic ethnicity**


``` r
race_x_eth <- get_population(race_type = 'race_eth', 
                             races = 'white', 
                             group_by = c('race_eth', 'hispanic'))
race_x_eth <- race_x_eth[, .(year, race_eth, hispanic, pop)]
print(setorder(race_x_eth, race_eth, hispanic))
```


|year |race_eth |hispanic     |     pop|
|:----|:--------|:------------|-------:|
|2023 |White    |Hispanic     |  156451|
|2023 |White    |Not Hispanic | 1231286|

## Using get_population with a pre-existing connection to hhsaw

Some users may not need/want to rely on `get_population`'s auto-connection to HHSAW via keyring. Users can instead pass an existing database connection through the mykey argument. The example below still uses keyring (since most `get_population` users are on the PH domain), but it can be replaced by `ActiveDirectoryIntegrated` type authentications to HHSAW for the KC lucky ducks.


``` r
# Via autoconnect
r1 = get_population()

mycon <- DBI::dbConnect(
  odbc::odbc(), 
  driver = getOption("rads.odbc_version"), 
  server = "kcitazrhpasqlprp16.azds.kingcounty.gov", 
  database = "hhs_analytics_workspace",
  uid = keyring::key_list('hhsaw')[["username"]], 
  pwd = keyring::key_get('hhsaw', keyring::key_list('hhsaw')[["username"]]), 
  Encrypt = "yes", 
  TrustServerCertificate = "yes", 
  Authentication = "ActiveDirectoryPassword")

r2 = get_population(mykey = mycon)

print(all.equal(r1,r2))
```

```
## [1] TRUE
```

-- *Updated March 06, 2025*
