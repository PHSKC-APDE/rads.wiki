


## Introduction

This vignette will provide some examples of ways to pull population data into R from the Azure cloud (thank you Jeremy!). Population numbers are estimated by the [WA Office of Financial Management (OFM) population unit](https://ofm.wa.gov/washington-data-research/population-demographics). OFM produces two sets of estimates: (1) [April 1 official population estimates](https://ofm.wa.gov/washington-data-research/population-demographics/population-estimates/april-1-official-population-estimates) for cities and towns and (2) [Small Area Estimates (SAE)](https://ofm.wa.gov/washington-data-research/population-demographics/population-estimates/small-area-estimates-program) for smaller geographies. The `get_population()` function pulls the SAE numbers and, when `round = T`, should be the same as those in [CHAT](https://secureaccess.wa.gov/doh/chat/Entry.mvc).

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
##     group_by = NULL, round = T, mykey = "hhsaw") 
## NULL
```

The standard arguments for get_population() are:

1) `kingco` \<\< Logical vector of length 1. Identifies whether you want population estimates limited to King County. Only impacts results for geo_type in c('blk', blkgrp', 'lgd', 'scd', 'tract', 'zip'). Default == TRUE.

2) `years` \<\< Numeric vector. Identifies which year(s) of data should be pulled. Default == c(2020).

3) `ages` \<\< Numeric vector. Identifies which age(s) should be pulled. Default == c(0:100), with 100 being the top coded value for 100:120.

4) `genders` \<\< Character vector of length 1 or 2. Identifies gender(s) should be pulled. The acceptable values are 'f', 'female', 'm', and 'male'. Default == c('f', 'm').

5) `races` \<\< Character vector of length 1 to 7. Identifies which race(s) or ethnicity should be pulled. The acceptable values are "aian", "asian", "black", "hispanic", "multiple", "nhpi", and "white". Default == all the possible values.

6) `race_type` \<\< Character vector of length 1. Identifies whether to pull race data with Hispanic as an ethnicity ("race") or Hispanic as a race ("race_eth"). Default == c("race_eth").

7) `geo_type` \<\< Character vector of length 1. Identifies the geographic level for which you want population estimates. The acceptable values are: 'blk', 'blkgrp', 'county', 'hra', 'kc', 'lgd' (WA State legislative districts), 'region', 'seattle', 'scd' (school districts), 'tract', and 'zip'. Default == "kc".

8) `group_by` \<\< Character vector of length 0 to 7. Identifies how you would like the data 'grouped' (i.e., stratified). Valid options are limited to: "years", "ages", "genders", "race", "race_eth", "fips_co", and "geo_id". Default == NULL, i.e., estimates are only grouped / aggregated by geography.

9) `round` \<\< Logical vector of length 1. Identifies whether or not population estimates should be returned as whole numbers. Default == TRUE.

10) `mykey` \<\< a character vector with the name of the `keyring::` key that provides access to the Health and Human Services Analytic Workspace (HHSAW). If you have never set your keyring before and or do not know what this is refering to, just type `keyring::key_set('hhsaw', username = 'ALastname@kingcounty.gov')` into your R console (making sure to replace the username). The default is 'hhsaw'.

There is no need to specify any or all of the arguments listed above. As the following example shows, the default arguments for `get_population` provide the overall most recent year's estimated King County population.


```r
get_population()[]
```

```
##        pop geo_type      geo_id year   age       gender                                            race_eth
## 1: 2260800       kc King County 2020 0-100 Female, Male aian, asian, black, hispanic, multiple, nhpi, white
```

------------------------------------------------------------------------

## Example analyses

***Note 1**: The use of `head()` below is not necessary. It is a convenience function that displays the first 6 rows of data and was used to keep the output in this vignette tidy.*

***Note 2**: The use of `[]` after get_population() is used to print the output to the console. Typically, you would not print the results but would save them as an object. E.g., `my.pop.est <- get_population()`.*

### Geographic estimates

**WA**


```r
get_population(geo_type = 'wa')[]
```

```
##        pop geo_type           geo_id year   age       gender                                            race_eth
## 1: 7656200       wa Washington State 2020 0-100 Female, Male aian, asian, black, hispanic, multiple, nhpi, white
```

**King County**


```r
get_population()[]
```

```
##        pop geo_type      geo_id year   age       gender                                            race_eth
## 1: 2260800       kc King County 2020 0-100 Female, Male aian, asian, black, hispanic, multiple, nhpi, white
```

**King County Regions**


```r
get_population(geo_type = c("region"),
               group_by = c("geo_id"))[]
```

```
##       pop geo_type  geo_id year   age       gender                                            race_eth
## 1: 761624   region Seattle 2020 0-100 Female, Male aian, asian, black, hispanic, multiple, nhpi, white
## 2: 776087   region   South 2020 0-100 Female, Male aian, asian, black, hispanic, multiple, nhpi, white
## 3: 136071   region   North 2020 0-100 Female, Male aian, asian, black, hispanic, multiple, nhpi, white
## 4: 587018   region    East 2020 0-100 Female, Male aian, asian, black, hispanic, multiple, nhpi, white
```

**King County Regions with `round=FALSE`**

Turn off rounding to get the exact (fractional) number of people estimated by OFM.


```r
rads::get_population(geo_type = 'region', 
                     round = F)[]
```

```
##         pop geo_type  geo_id year   age       gender                                            race_eth
## 1: 761624.3   region Seattle 2020 0-100 Female, Male aian, asian, black, hispanic, multiple, nhpi, white
## 2: 776086.6   region   South 2020 0-100 Female, Male aian, asian, black, hispanic, multiple, nhpi, white
## 3: 136070.6   region   North 2020 0-100 Female, Male aian, asian, black, hispanic, multiple, nhpi, white
## 4: 587018.5   region    East 2020 0-100 Female, Male aian, asian, black, hispanic, multiple, nhpi, white
```

**King County HRAs**


```r
head(get_population(geo_type = c("hra"), group_by = c("geo_id"))[])  
```

```
##      pop geo_type              geo_id geo_id_code year   age       gender                                            race_eth
## 1: 44870      hra        Auburn-North        1000 2020 0-100 Female, Male aian, asian, black, hispanic, multiple, nhpi, white
## 2: 28373      hra        Auburn-South        1100 2020 0-100 Female, Male aian, asian, black, hispanic, multiple, nhpi, white
## 3: 63248      hra             Ballard        2000 2020 0-100 Female, Male aian, asian, black, hispanic, multiple, nhpi, white
## 4: 43457      hra Beacon/Gtown/S.Park        2100 2020 0-100 Female, Male aian, asian, black, hispanic, multiple, nhpi, white
## 5: 59147      hra Capitol Hill/E.lake        2200 2020 0-100 Female, Male aian, asian, black, hispanic, multiple, nhpi, white
## 6: 55924      hra     Central Seattle        2300 2020 0-100 Female, Male aian, asian, black, hispanic, multiple, nhpi, white
```

**King County Zip codes**


```r
head(get_population(geo_type = c("zip"), group_by = c("geo_id"))[])  
```

```
##      pop geo_type geo_id year   age       gender                                            race_eth
## 1: 35718      zip  98001 2020 0-100 Female, Male aian, asian, black, hispanic, multiple, nhpi, white
## 2: 35292      zip  98002 2020 0-100 Female, Male aian, asian, black, hispanic, multiple, nhpi, white
## 3: 49731      zip  98003 2020 0-100 Female, Male aian, asian, black, hispanic, multiple, nhpi, white
## 4: 36244      zip  98004 2020 0-100 Female, Male aian, asian, black, hispanic, multiple, nhpi, white
## 5: 20140      zip  98005 2020 0-100 Female, Male aian, asian, black, hispanic, multiple, nhpi, white
## 6: 40395      zip  98006 2020 0-100 Female, Male aian, asian, black, hispanic, multiple, nhpi, white
```

**King County Census Tracts**


```r
head(get_population(geo_type = c("tract"), group_by = c("geo_id"))[])  
```

```
##     pop geo_type      geo_id year   age       gender                                            race_eth
## 1: 8157    tract 53033000100 2020 0-100 Female, Male aian, asian, black, hispanic, multiple, nhpi, white
## 2: 8511    tract 53033000200 2020 0-100 Female, Male aian, asian, black, hispanic, multiple, nhpi, white
## 3: 2861    tract 53033000300 2020 0-100 Female, Male aian, asian, black, hispanic, multiple, nhpi, white
## 4: 6613    tract 53033000401 2020 0-100 Female, Male aian, asian, black, hispanic, multiple, nhpi, white
## 5: 5375    tract 53033000402 2020 0-100 Female, Male aian, asian, black, hispanic, multiple, nhpi, white
## 6: 3367    tract 53033000500 2020 0-100 Female, Male aian, asian, black, hispanic, multiple, nhpi, white
```

**King County Census Block Groups**


```r
head(get_population(geo_type = c("blkgrp"), group_by = c("geo_id"))[])  
```

```
##     pop geo_type       geo_id year   age       gender                                            race_eth
## 1: 1341   blkgrp 530330001001 2020 0-100 Female, Male aian, asian, black, hispanic, multiple, nhpi, white
## 2: 1782   blkgrp 530330001002 2020 0-100 Female, Male aian, asian, black, hispanic, multiple, nhpi, white
## 3: 1630   blkgrp 530330001003 2020 0-100 Female, Male aian, asian, black, hispanic, multiple, nhpi, white
## 4: 2172   blkgrp 530330001004 2020 0-100 Female, Male aian, asian, black, hispanic, multiple, nhpi, white
## 5: 1231   blkgrp 530330001005 2020 0-100 Female, Male aian, asian, black, hispanic, multiple, nhpi, white
## 6: 1159   blkgrp 530330002001 2020 0-100 Female, Male aian, asian, black, hispanic, multiple, nhpi, white
```

**King County Census Blocks**


```r
head(get_population(geo_type = c("blk"), group_by = c("geo_id"))[])  
```

```
##    pop geo_type          geo_id year   age       gender                                            race_eth
## 1:   1      blk 530330001001001 2020 0-100 Female, Male aian, asian, black, hispanic, multiple, nhpi, white
## 2:  70      blk 530330001001002 2020 0-100 Female, Male aian, asian, black, hispanic, multiple, nhpi, white
## 3:  81      blk 530330001001006 2020 0-100 Female, Male aian, asian, black, hispanic, multiple, nhpi, white
## 4:  19      blk 530330001001009 2020 0-100 Female, Male aian, asian, black, hispanic, multiple, nhpi, white
## 5:  25      blk 530330001001010 2020 0-100 Female, Male aian, asian, black, hispanic, multiple, nhpi, white
## 6:  66      blk 530330001001011 2020 0-100 Female, Male aian, asian, black, hispanic, multiple, nhpi, white
```

### Other simple arguments

**King County multiple years combined**


```r
get_population(years = 2017:2019)[]
```

```
##        pop geo_type      geo_id      year   age       gender                                            race_eth
## 1: 6570200       kc King County 2017-2019 0-100 Female, Male aian, asian, black, hispanic, multiple, nhpi, white
```

**King County multiple years stratified**


```r
get_population(years = 2017:2019, 
               group_by = "years")[]
```

```
##        pop geo_type      geo_id year   age       gender                                            race_eth
## 1: 2153700       kc King County 2017 0-100 Female, Male aian, asian, black, hispanic, multiple, nhpi, white
## 2: 2190200       kc King County 2018 0-100 Female, Male aian, asian, black, hispanic, multiple, nhpi, white
## 3: 2226300       kc King County 2019 0-100 Female, Male aian, asian, black, hispanic, multiple, nhpi, white
```

**King County multiple ages combined**


```r
get_population(ages = 65:70)[]
```

```
##       pop geo_type      geo_id year   age       gender                                            race_eth
## 1: 115111       kc King County 2020 65-70 Female, Male aian, asian, black, hispanic, multiple, nhpi, white
```

**King County multiple ages stratified**


```r
get_population(ages = 65:70, group_by = "ages")[]
```

```
##      pop geo_type      geo_id year age       gender                                            race_eth
## 1: 22873       kc King County 2020  65 Female, Male aian, asian, black, hispanic, multiple, nhpi, white
## 2: 21652       kc King County 2020  66 Female, Male aian, asian, black, hispanic, multiple, nhpi, white
## 3: 20599       kc King County 2020  67 Female, Male aian, asian, black, hispanic, multiple, nhpi, white
## 4: 17291       kc King County 2020  68 Female, Male aian, asian, black, hispanic, multiple, nhpi, white
## 5: 15884       kc King County 2020  69 Female, Male aian, asian, black, hispanic, multiple, nhpi, white
## 6: 16812       kc King County 2020  70 Female, Male aian, asian, black, hispanic, multiple, nhpi, white
```

**King County female only**


```r
get_population(genders = "F")[]
```

```
##        pop geo_type      geo_id year   age gender                                            race_eth
## 1: 1129225       kc King County 2020 0-100 Female aian, asian, black, hispanic, multiple, nhpi, white
```

**King County gender stratified**


```r
get_population(group_by = "genders")[]
```

```
##        pop geo_type      geo_id year   age gender                                            race_eth
## 1: 1131575       kc King County 2020 0-100   Male aian, asian, black, hispanic, multiple, nhpi, white
## 2: 1129225       kc King County 2020 0-100 Female aian, asian, black, hispanic, multiple, nhpi, white
```

**King County AIAN (not Hispanic)**


```r
get_population(races = "aian", race_type = "race_eth")[]
```

```
##      pop geo_type      geo_id year   age       gender race_eth
## 1: 13703       kc King County 2020 0-100 Female, Male     aian
```

**King County AIAN (regardless of Hispanic ethnicity)**


```r
get_population(races = "aian", race_type = "race")[]
```

```
##      pop geo_type      geo_id year   age       gender race
## 1: 23056       kc King County 2020 0-100 Female, Male aian
```

**King County stratified by Hispanic as race**


```r
get_population(race_type = "race_eth", group_by = "race_eth")[]
```

```
##        pop geo_type      geo_id year   age       gender      race_eth
## 1: 1303935       kc King County 2020 0-100 Female, Male         White
## 2:  152999       kc King County 2020 0-100 Female, Male         Black
## 3:   13703       kc King County 2020 0-100 Female, Male          AIAN
## 4:  107040       kc King County 2020 0-100 Female, Male Multiple race
## 5:  233923       kc King County 2020 0-100 Female, Male      Hispanic
## 6:  429652       kc King County 2020 0-100 Female, Male         Asian
## 7:   19548       kc King County 2020 0-100 Female, Male          NHPI
```

**King County stratified by race (Hispanic as ethnicity)**


```r
get_population(race_type = "race", group_by = "race")[]
```

```
##        pop geo_type      geo_id year   age       gender          race
## 1: 1495057       kc King County 2020 0-100 Female, Male         White
## 2:  162296       kc King County 2020 0-100 Female, Male         Black
## 3:   23056       kc King County 2020 0-100 Female, Male          AIAN
## 4:  124087       kc King County 2020 0-100 Female, Male Multiple race
## 5:  435386       kc King County 2020 0-100 Female, Male         Asian
## 6:   20918       kc King County 2020 0-100 Female, Male          NHPI
## 7:  233923       kc King County 2020 0-100 Female, Male      Hispanic
```

### Complex arguments

**King County regions stratified by year and gender**


```r
get_population(geo_type = "region", 
               years = 2017:2019, 
               group_by = c("geo_id", "years", "genders"))[]
```

```
##        pop geo_type  geo_id year   age gender                                            race_eth
##  1: 355807   region Seattle 2017 0-100 Female aian, asian, black, hispanic, multiple, nhpi, white
##  2: 363819   region Seattle 2018 0-100 Female aian, asian, black, hispanic, multiple, nhpi, white
##  3: 371891   region Seattle 2019 0-100 Female aian, asian, black, hispanic, multiple, nhpi, white
##  4: 358410   region Seattle 2017 0-100   Male aian, asian, black, hispanic, multiple, nhpi, white
##  5: 367101   region Seattle 2018 0-100   Male aian, asian, black, hispanic, multiple, nhpi, white
##  6: 375933   region Seattle 2019 0-100   Male aian, asian, black, hispanic, multiple, nhpi, white
##  7: 376381   region   South 2017 0-100   Male aian, asian, black, hispanic, multiple, nhpi, white
##  8: 377281   region   South 2017 0-100 Female aian, asian, black, hispanic, multiple, nhpi, white
##  9: 381035   region   South 2018 0-100   Male aian, asian, black, hispanic, multiple, nhpi, white
## 10: 381608   region   South 2018 0-100 Female aian, asian, black, hispanic, multiple, nhpi, white
## 11: 384809   region   South 2019 0-100   Male aian, asian, black, hispanic, multiple, nhpi, white
## 12: 384875   region   South 2019 0-100 Female aian, asian, black, hispanic, multiple, nhpi, white
## 13:  63264   region   North 2017 0-100   Male aian, asian, black, hispanic, multiple, nhpi, white
## 14:  65730   region   North 2017 0-100 Female aian, asian, black, hispanic, multiple, nhpi, white
## 15:  64237   region   North 2018 0-100   Male aian, asian, black, hispanic, multiple, nhpi, white
## 16:  66616   region   North 2018 0-100 Female aian, asian, black, hispanic, multiple, nhpi, white
## 17:  65646   region   North 2019 0-100   Male aian, asian, black, hispanic, multiple, nhpi, white
## 18:  68115   region   North 2019 0-100 Female aian, asian, black, hispanic, multiple, nhpi, white
## 19: 278340   region    East 2017 0-100   Male aian, asian, black, hispanic, multiple, nhpi, white
## 20: 278486   region    East 2017 0-100 Female aian, asian, black, hispanic, multiple, nhpi, white
## 21: 282887   region    East 2018 0-100   Male aian, asian, black, hispanic, multiple, nhpi, white
## 22: 282896   region    East 2018 0-100 Female aian, asian, black, hispanic, multiple, nhpi, white
## 23: 287591   region    East 2019 0-100   Male aian, asian, black, hispanic, multiple, nhpi, white
## 24: 287441   region    East 2019 0-100 Female aian, asian, black, hispanic, multiple, nhpi, white
##        pop geo_type  geo_id year   age gender                                            race_eth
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
##            pop geo_type  geo_id year   age gender race_eth
##  1:  5166.6387   region Seattle 2017 16-25 Female Hispanic
##  2: 12050.7535   region Seattle 2017 16-25 Female    Asian
##  3:  5304.4328   region Seattle 2018 16-25 Female Hispanic
##  4: 12852.6707   region Seattle 2018 16-25 Female    Asian
##  5:  5461.9309   region Seattle 2019 16-25 Female Hispanic
##  6: 13680.7887   region Seattle 2019 16-25 Female    Asian
##  7:  9085.5216   region   South 2017 16-25 Female Hispanic
##  8:  9135.2329   region   South 2018 16-25 Female Hispanic
##  9:  9166.8226   region   South 2019 16-25 Female Hispanic
## 10:  1344.2301   region   North 2017 16-25 Female    Asian
## 11:  1415.6761   region   North 2018 16-25 Female    Asian
## 12:  1504.3222   region   North 2019 16-25 Female    Asian
## 13:   812.6681   region   North 2017 16-25 Female Hispanic
## 14:   834.7468   region   North 2018 16-25 Female Hispanic
## 15:   857.0914   region   North 2019 16-25 Female Hispanic
## 16:  2464.3317   region    East 2017 16-25 Female Hispanic
## 17:  5344.9752   region    East 2017 16-25 Female    Asian
## 18:  2506.7903   region    East 2018 16-25 Female Hispanic
## 19:  5602.3695   region    East 2018 16-25 Female    Asian
## 20:  2550.4508   region    East 2019 16-25 Female Hispanic
## 21:  5913.1718   region    East 2019 16-25 Female    Asian
## 22:  7802.6359   region   South 2017 16-25 Female    Asian
## 23:  8125.3239   region   South 2018 16-25 Female    Asian
## 24:  8450.6634   region   South 2019 16-25 Female    Asian
##            pop geo_type  geo_id year   age gender race_eth
```
