


## Introduction

This vignette will provide some examples of ways to pull population data into R from the Azure cloud (thank you Jeremy!). 

As of 02/2023, there are two sets of population estimates. 

The first, [frankenpop/Population Interim Estimates (PIE)](https://github.com/PHSKC-APDE/frankenpop) were created by APDE. They are based on 2020 geographies for 2000 - 2022+.

The second (and older/outdated ones), between 2000 and 2020 derive are Population numbers are estimated by the [WA Office of Financial Management (OFM) population unit](https://ofm.wa.gov/washington-data-research/population-demographics). OFM produces two sets of estimates: (1) [April 1 official population estimates](https://ofm.wa.gov/washington-data-research/population-demographics/population-estimates/april-1-official-population-estimates) for cities and towns and (2) [Small Area Estimates (SAE)](https://ofm.wa.gov/washington-data-research/population-demographics/population-estimates/small-area-estimates-program) for smaller geographies. The `get_population()` function pulls the SAE numbers and, when `round = T`, should be the same as those in [CHAT](https://secureaccess.wa.gov/doh/chat/Entry.mvc).

**NOTE!!** To get the most out of this vignette, I highly recommend that you actually type each and every bit of code into R. Doing so will almost definitely help you learn the syntax much faster than just reading the vignette or copying and pasting the code.

## `get_population` arguments

Arguments are the values that we send to a function when it is called. Generally, typing `args(my_function_of_interest)` will return the possible arguments including any defaults. For example,


```r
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

The standard arguments for get_population() are:

1) `kingco` \<\< Logical vector of length 1. Identifies whether you want population estimates limited to King County. Only impacts results for geo_type in c('blk', blkgrp', 'lgd', 'scd', 'tract', 'zip'). Default == TRUE.

2) `years` \<\< Numeric vector. Identifies which year(s) of data should be pulled. Default == 2022.

3) `ages` \<\< Numeric vector. Identifies which age(s) should be pulled. Default == c(0:100), with 100 being the top coded value for 100:120.

4) `genders` \<\< Character vector of length 1 or 2. Identifies gender(s) should be pulled. The acceptable values are 'f', 'female', 'm', and 'male'. Default == c('f', 'm').

5) `races` \<\< Character vector of length 1 to 7. Identifies which race(s) or ethnicity should be pulled. The acceptable values are "aian", "asian", "black", "hispanic", "multiple", "nhpi", and "white". Default == all the possible values.

6) `race_type` \<\< Character vector of length 1. Identifies whether to pull race data with Hispanic as an ethnicity ("race") or Hispanic as a race ("race_eth"). Default == c("race_eth").

7) `geo_type` \<\< Character vector of length 1. Identifies the geographic level for which you want population estimates. The acceptable values are: 'blk', 'blkgrp', 'county', 'hra', 'kc', 'lgd' (WA State legislative districts), 'region', 'seattle', 'scd' (school districts), 'tract', and 'zip'. Default == "kc".

8) `group_by` \<\< Character vector of length 0 to 7. Identifies how you would like the data 'grouped' (i.e., stratified). Valid options are limited to: "years", "ages", "genders", "race", "race_eth", "fips_co", and "geo_id". Default == NULL, i.e., estimates are only grouped / aggregated by geography (e.g. geo_id is always included).

9) `round` \<\< Logical vector of length 1. Identifies whether or not population estimates should be returned as whole numbers. Default == FALSE.

10) `mykey` \<\< a character vector with the name of the `keyring::` key that provides access to the Health and Human Services Analytic Workspace (HHSAW). If you have never set your keyring before and or do not know what this is referring to, just type `keyring::key_set('hhsaw', username = 'ALastname@kingcounty.gov')` into your R console (making sure to replace the username). The default is 'hhsaw'.

11) census_vintage \<\< Either 2010 or 2020. Specifies the anchor census of the desired estimates. Default is 2020

12) geo_vintage \<\< Either 2010 or 2020. Specifies the anchor census for geographies. For example, 2020 will return geographies based on 2020 blocks. Default is 2020

13) schema \<\< Unless you are a power user, don't mess with this

14) table_prefix \<\< unless you are a power user, don't mess with this

15) return_query \<\< logical. Rather than returning results, the query/queries used to fetch the results are provided

There is no need to specify any or all of the arguments listed above. As the following example shows, the default arguments for `get_population` provide the overall most recent year's estimated King County population.


```r
get_population()[]
```

```
##        pop geo_type      geo_id year   age       gender                                                 race_eth
## 1: 2317700       kc King County 2022 0-100 Female, Male AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White
```

------------------------------------------------------------------------

## Example analyses

***Note 1**: The use of `head()` below is not necessary. It is a convenience function that displays the first 6 rows of data and was used to keep the output in this vignette tidy.*

***Note 2**: The use of `[]` after get_population() is used to print the output to the console. Typically, you would not print the results but would save them as an object. E.g., `my.pop.est <- get_population()`.*

### Geographic estimates

**WA**


```r
get_population(geo_type = 'wa', round = TRUE)[]
```

```
##        pop geo_type           geo_id year   age       gender                                                 race_eth geo_id_code
## 1: 7864400       wa Washington State 2022 0-100 Female, Male AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White          53
```

**King County**


```r
get_population(round = T)[]
```

```
##        pop geo_type      geo_id year   age       gender                                                 race_eth
## 1: 2317700       kc King County 2022 0-100 Female, Male AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White
```

**King County Regions**


```r
get_population(geo_type = c("region"),
               group_by = c("geo_id"),
               round = TRUE)[]
```

```
##       pop geo_type  geo_id year   age       gender                                                 race_eth geo_id_code
## 1: 604247   region    East 2022 0-100 Female, Male AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White           1
## 2: 813811   region   South 2022 0-100 Female, Male AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White           4
## 3: 758970   region Seattle 2022 0-100 Female, Male AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White           3
## 4: 140672   region   North 2022 0-100 Female, Male AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White           2
```

**King County Regions with `round=FALSE`**

Turn off rounding to get the exact (fractional) number of people estimated.


```r
rads::get_population(geo_type = 'region', 
                     round = F)[]
```

```
##         pop geo_type  geo_id year   age       gender                                                 race_eth geo_id_code
## 1: 604247.3   region    East 2022 0-100 Female, Male AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White           1
## 2: 813811.0   region   South 2022 0-100 Female, Male AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White           4
## 3: 758969.5   region Seattle 2022 0-100 Female, Male AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White           3
## 4: 140672.2   region   North 2022 0-100 Female, Male AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White           2
```

**King County HRAs**


```r
head(get_population(geo_type = c("hra"), group_by = c("geo_id"))[])  
```

```
##         pop geo_type                                               geo_id year   age       gender                                                 race_eth geo_id_code
## 1: 21184.72      hra                                            Covington 2022 0-100 Female, Male AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White          11
## 2: 54859.13      hra                                    Seattle - Ballard 2022 0-100 Female, Male AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White          55
## 3: 45844.42      hra                         Green Lake and Phinney Ridge 2022 0-100 Female, Male AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White          52
## 4: 37251.63      hra Seattle - Broadview, Haller Lake, and Licton Springs 2022 0-100 Female, Male AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White          58
## 5: 39355.93      hra                              Fremont and Wallingford 2022 0-100 Female, Male AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White          46
## 6: 50170.42      hra                     Bear Creek and Greater Sammamish 2022 0-100 Female, Male AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White          54
```

**King County Zip codes**


```r
head(get_population(geo_type = c("zip"), group_by = c("geo_id"))[])  
```

```
##         pop geo_type geo_id year   age       gender                                                 race_eth
## 1: 54830.48      zip  98115 2022 0-100 Female, Male AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White
## 2: 20781.87      zip  98177 2022 0-100 Female, Male AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White
## 3: 49713.01      zip  98042 2022 0-100 Female, Male AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White
## 4: 13399.54      zip  98077 2022 0-100 Female, Male AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White
## 5: 16443.72      zip  98065 2022 0-100 Female, Male AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White
## 6: 16164.66      zip  98045 2022 0-100 Female, Male AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White
```

**King County Census Tracts**


```r
head(get_population(geo_type = c("tract"), group_by = c("geo_id"), ages = 18, census_vintage = 2020, geo_vintage = 2020)[])  
```

```
##         pop geo_type      geo_id year age       gender                                                 race_eth
## 1: 66.28821    tract 53033032332 2022  18 Female, Male AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White
## 2: 99.04720    tract 53033032704 2022  18 Female, Male AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White
## 3: 92.52864    tract 53033030005 2022  18 Female, Male AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White
## 4: 16.93187    tract 53033003900 2022  18 Female, Male AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White
## 5: 44.59747    tract 53033004301 2022  18 Female, Male AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White
## 6: 71.44495    tract 53033032006 2022  18 Female, Male AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White
```

**King County Census Block Groups**


```r
head(get_population(geo_type = c("blkgrp"), group_by = c("geo_id"), ages = 18,census_vintage = 2020, geo_vintage = 2020)[])  
```

```
##          pop geo_type       geo_id year age       gender                                                 race_eth
## 1:  1.309681   blkgrp 530330082003 2022  18 Female, Male AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White
## 2: 18.960183   blkgrp 530330117001 2022  18 Female, Male AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White
## 3: 20.787801   blkgrp 530330217011 2022  18 Female, Male AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White
## 4: 25.376225   blkgrp 530330319091 2022  18 Female, Male AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White
## 5: 14.282718   blkgrp 530330325003 2022  18 Female, Male AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White
## 6: 10.758985   blkgrp 530330231001 2022  18 Female, Male AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White
```

**King County Census Blocks**


```r
#ages added to make things go faster
head(get_population(geo_type = c("blk"), group_by = c("geo_id"), ages = 18, census_vintage = 2020, geo_vintage = 2020)[])  
```

```
##            pop geo_type          geo_id year age       gender                                                 race_eth
## 1: 6.428355049      blk 530330273003001 2022  18 Female, Male AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White
## 2: 2.103630224      blk 530330312022016 2022  18 Female, Male AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White
## 3: 0.001835641      blk 530330327032035 2022  18 Female, Male AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White
## 4: 0.453266915      blk 530330323153003 2022  18 Female, Male AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White
## 5: 0.110899279      blk 530330031005012 2022  18 Female, Male AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White
## 6: 0.370516481      blk 530330092002014 2022  18 Female, Male AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White
```

### Other simple arguments

**King County multiple years combined**


```r
get_population(years = 2017:2019)[]
```

```
##        pop geo_type      geo_id      year   age       gender                                                 race_eth
## 1: 6590714       kc King County 2017-2019 0-100 Female, Male AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White
```

**King County multiple years stratified**


```r
get_population(years = 2017:2019, 
               group_by = "years")[]
```

```
##        pop geo_type      geo_id year   age       gender                                                 race_eth
## 1: 2159597       kc King County 2017 0-100 Female, Male AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White
## 2: 2234092       kc King County 2019 0-100 Female, Male AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White
## 3: 2197025       kc King County 2018 0-100 Female, Male AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White
```

**King County multiple ages combined**


```r
get_population(ages = 65:70)[]
```

```
##         pop geo_type      geo_id year   age       gender                                                 race_eth
## 1: 127610.9       kc King County 2022 65-70 Female, Male AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White
```

**King County multiple ages stratified**


```r
get_population(ages = 65:70, group_by = "ages")[]
```

```
##         pop geo_type      geo_id year age       gender                                                 race_eth
## 1: 19089.56       kc King County 2022  68 Female, Male AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White
## 2: 23812.15       kc King County 2022  66 Female, Male AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White
## 3: 25375.36       kc King County 2022  65 Female, Male AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White
## 4: 17479.23       kc King County 2022  69 Female, Male AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White
## 5: 19311.89       kc King County 2022  70 Female, Male AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White
## 6: 22542.67       kc King County 2022  67 Female, Male AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White
```

**King County female only**


```r
get_population(genders = "F")[]
```

```
##        pop geo_type      geo_id year   age       gender                                                 race_eth
## 1: 1149276       kc King County 2022 0-100 Female, Male AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White
```

**King County gender stratified**


```r
get_population(group_by = "genders")[]
```

```
##        pop geo_type      geo_id year   age gender                                                 race_eth
## 1: 1168424       kc King County 2022 0-100 Female AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White
## 2: 1149276       kc King County 2022 0-100   Male AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White
```

**King County AIAN (not Hispanic)**


```r
get_population(races = "aian", race_type = "race_eth")[]
```

```
##      pop geo_type      geo_id year   age       gender race_eth
## 1: 11936       kc King County 2022 0-100 Female, Male     AIAN
```

**King County AIAN (regardless of Hispanic ethnicity)**


```r
get_population(races = "aian", race_type = "race", group_by = 'race')[]
```

```
##         pop geo_type      geo_id year   age       gender race
## 1: 44829.39       kc King County 2022 0-100 Female, Male AIAN
```

**King County stratified by Hispanic as race**


```r
get_population(race_type = "race_eth", group_by = "race_eth")[]
```

```
##        pop geo_type      geo_id year   age       gender      race_eth
## 1: 1229997       kc King County 2022 0-100 Female, Male         White
## 2:   11936       kc King County 2022 0-100 Female, Male          AIAN
## 3:  149831       kc King County 2022 0-100 Female, Male Multiple race
## 4:  158385       kc King County 2022 0-100 Female, Male         Black
## 5:   20712       kc King County 2022 0-100 Female, Male          NHPI
## 6:  259077       kc King County 2022 0-100 Female, Male      Hispanic
## 7:  487762       kc King County 2022 0-100 Female, Male         Asian
```

**King County stratified by race (Hispanic as ethnicity)**


```r
get_population(race_type = "race", group_by = "race")[]
```

```
##           pop geo_type      geo_id year   age       gender          race
## 1: 1396462.08       kc King County 2022 0-100 Female, Male         White
## 2:   44829.39       kc King County 2022 0-100 Female, Male          AIAN
## 3:  181480.94       kc King County 2022 0-100 Female, Male Multiple race
## 4:  172776.59       kc King County 2022 0-100 Female, Male         Black
## 5:   23542.04       kc King County 2022 0-100 Female, Male          NHPI
## 6:  498609.00       kc King County 2022 0-100 Female, Male         Asian
```

### Complex arguments

**King County regions stratified by year and gender**


```r
get_population(geo_type = "region", 
               years = 2017:2019, 
               group_by = c("geo_id", "years", "genders"))[]
```

```
##           pop geo_type  geo_id year   age gender                                                 race_eth geo_id_code
##  1: 364319.91   region Seattle 2019 0-100 Female AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White           3
##  2:  66971.00   region   North 2019 0-100 Female AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White           2
##  3: 274738.58   region    East 2017 0-100   Male AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White           1
##  4: 343652.77   region Seattle 2017 0-100   Male AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White           3
##  5: 356579.95   region Seattle 2018 0-100 Female AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White           3
##  6:  68658.46   region   North 2019 0-100   Male AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White           2
##  7: 393925.39   region   South 2017 0-100 Female AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White           4
##  8: 400729.23   region   South 2018 0-100 Female AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White           4
##  9:  65544.96   region   North 2018 0-100 Female AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White           2
## 10: 390644.89   region   South 2017 0-100   Male AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White           4
## 11: 281457.23   region    East 2018 0-100 Female AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White           1
## 12: 278948.54   region    East 2018 0-100   Male AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White           1
## 13: 349086.40   region Seattle 2017 0-100 Female AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White           3
## 14: 401262.53   region   South 2019 0-100   Male AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White           4
## 15: 396464.02   region   South 2018 0-100   Male AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White           4
## 16:  64461.86   region   North 2017 0-100 Female AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White           2
## 17: 350061.21   region Seattle 2018 0-100   Male AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White           3
## 18:  67240.10   region   North 2018 0-100   Male AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White           2
## 19: 356595.04   region Seattle 2019 0-100   Male AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White           3
## 20: 406523.53   region   South 2019 0-100 Female AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White           4
## 21: 286357.67   region    East 2019 0-100 Female AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White           1
## 22:  66304.37   region   North 2017 0-100   Male AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White           2
## 23: 283404.07   region    East 2019 0-100   Male AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White           1
## 24: 276782.68   region    East 2017 0-100 Female AIAN, Asian, Black, Hispanic, Multiple race, NHPI, White           1
##           pop geo_type  geo_id year   age gender                                                 race_eth geo_id_code
```

**King County regions stratified by year -- Female Hispanic and Asian-NH residents aged 16-25 only -- not rounded**

```r
get_population(ages = 16:25, 
               genders = "F", 
               years = 2017:2019, 
               races = c("hispanic", "asian"), 
               geo_type = "region", 
               race_type = "race_eth", 
               group_by = c("geo_id", "years", "race_eth"), 
               round = F)[]
```

```
##            pop geo_type  geo_id year   age       gender race_eth geo_id_code
##  1:  2667.0232   region    East 2019 16-25 Female, Male Hispanic           1
##  2:  2623.1043   region    East 2018 16-25 Female, Male Hispanic           1
##  3:  7554.2580   region   South 2017 16-25 Female, Male    Asian           4
##  4:  1175.3709   region   North 2017 16-25 Female, Male    Asian           2
##  5:  5660.6945   region    East 2017 16-25 Female, Male    Asian           1
##  6:  2560.8123   region    East 2017 16-25 Female, Male Hispanic           1
##  7:  6587.3946   region Seattle 2017 16-25 Female, Male Hispanic           3
##  8: 11458.4372   region Seattle 2018 16-25 Female, Male    Asian           3
##  9: 12104.7699   region Seattle 2019 16-25 Female, Male    Asian           3
## 10:   937.7937   region   North 2019 16-25 Female, Male Hispanic           2
## 11:  7816.2854   region   South 2018 16-25 Female, Male    Asian           4
## 12:   912.5873   region   North 2018 16-25 Female, Male Hispanic           2
## 13:  5968.5092   region    East 2018 16-25 Female, Male    Asian           1
## 14:  8889.4782   region   South 2017 16-25 Female, Male Hispanic           4
## 15:  8864.3215   region   South 2019 16-25 Female, Male Hispanic           4
## 16:  8057.2505   region   South 2019 16-25 Female, Male    Asian           4
## 17:  8903.3568   region   South 2018 16-25 Female, Male Hispanic           4
## 18:  1221.9017   region   North 2018 16-25 Female, Male    Asian           2
## 19:  6333.8838   region    East 2019 16-25 Female, Male    Asian           1
## 20:  1292.1552   region   North 2019 16-25 Female, Male    Asian           2
## 21:  7312.6263   region Seattle 2019 16-25 Female, Male Hispanic           3
## 22:  6914.4891   region Seattle 2018 16-25 Female, Male Hispanic           3
## 23: 10838.7315   region Seattle 2017 16-25 Female, Male    Asian           3
## 24:   888.2248   region   North 2017 16-25 Female, Male Hispanic           2
##            pop geo_type  geo_id year   age       gender race_eth geo_id_code
```
