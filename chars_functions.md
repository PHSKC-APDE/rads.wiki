# CHARS Functions


# Introduction

The [rads package](https://github.com/PHSKC-APDE/rads/) has a suite of
tools designed to facilitate and accelerate the analysis of standardized
CHARS (Comprehensive Hospital Abstract Reporting System) data. Combining
the `rads` functions below with the clean CHARS data (or with practice
data from `rads.data`, which is installed automatically with rads)
should allow analysts to conduct custom analyses with relative ease. The
core `rads` CHARS functions are:

- `chars_icd_ccs()`: view available CHARS ICD-9-CM and ICD-10-CM
  descriptions as well as ‘superlevel’, ‘broad’, ‘midlevel’, and
  ‘detailed’ aggregations derived from [AHRQ’s HCUP
  CCSR](https://hcup-us.ahrq.gov/toolssoftware/ccsr/ccs_refined.jsp)
  that can be used with `chars_icd_ccs_count()`
- `chars_icd_ccs_count()`: generate counts of CHARS hospitalizations
  using ICD-9-CM or ICD-10-CM descriptions or ‘superlevel’, ‘broad’,
  ‘midlevel’, and ‘detailed’ categories.
- `chars_injury_matrix()`: view all available intents and mechanisms
  that can be used with `chars_injury_matrix_count()` (2012+)
- `chars_injury_matrix_count()`: generate counts of injury related
  hospitalizations by intent and mechanism (2012+)
- `chars_validate_data()`: validate that your CHARS dataset has the
  proper structure and columns needed for the injury and ICD-CM analysis
  functions

All of these functions have detailed help files that are accessible by
typing `?function_name`, e.g. `?chars_injury_matrix_count`. Some
examples for how to use these functions are given below.

***A few quick notes before we begin …***

- If you are new to ICD-10-CM diagnosis codes, we recommend you first
  read the [ICD-10-CM
  wiki](https://github.com/PHSKC-APDE/rads.data/wiki/ICD-10-CM) in
  `rads.data`.
- `chars_injury_matrix()` and `chars_injury_matrix_count()` are agnostic
  as to whether the underlying data are ICD-9-CM (2012-2015) or
  ICD-10-CM (2016+).
- `chars_icd_ccs()` & `chars_icd_ccs_count()` need you to specify which
  ICD-CM version you have in your data. This means you can analyze
  2012-2015 data or 2016+ data, but not both at the same time in a
  single command.
- If you want to create age-adjusted rates, we recommend you read the
  [age_standardize](https://github.com/PHSKC-APDE/rads/wiki/age_standardize)
  and
  [calculating_rates_with_rads](https://github.com/PHSKC-APDE/rads/wiki/calculating_rates_with_rads)
  vignettes after working through this one.

# Set up the environment

``` r
rm(list=ls())
library(rads)
library(data.table)
```

# Getting CHARS data

If you’re learning to work with CHARS data, or developing new analysis
code, or want to structure your own data for use with these functions,
we provide a synthetic dataset that mimics the structure of real CHARS
data. This privacy-safe dataset is automatically available when you
install `rads` and contains over 250,000 hospitalization records.

``` r
# Load the synthetic CHARS data
charsDT <- rads.data::synthetic_chars

# View the structure
str(charsDT)
```

    Classes 'data.table' and 'data.frame':  2128364 obs. of  12 variables:
     $ seq_no              : int  1 2 3 4 5 6 7 8 9 10 ...
     $ year                : int  2020 2020 2020 2020 2020 2020 2020 2020 2020 2020 ...
     $ age                 : int  41 41 41 41 41 41 41 41 41 41 ...
     $ sex                 : chr  "Female" "Female" "Female" "Female" ...
     $ race                : chr  "White" "White" "White" "White" ...
     $ diag1               : chr  "F250" "F250" "F250" "F250" ...
     $ injury_nature_broad : logi  FALSE FALSE FALSE FALSE FALSE FALSE ...
     $ injury_nature_narrow: logi  FALSE FALSE FALSE FALSE FALSE FALSE ...
     $ injury_intent       : chr  NA NA NA NA ...
     $ injury_mechanism    : chr  NA NA NA NA ...
     $ temperament         : chr  "Active" "Calm" "Active" "Active" ...
     $ creation_date       : Date, format: "2026-12-15" "2026-12-15" ...
     - attr(*, ".internal.selfref")=<pointer: (nil)> 

The synthetic dataset includes the key columns needed for injury and
ICD-10-CM analyses with this package’s functions:

- `seq_no`: unique patient-visit identifier
- `diag1`: ICD-10-CM primary diagnosis code
- `injury_nature_broad` & `injury_nature_narrow`: designation of the
  type of injury definition used. ‘narrow’ follows the CDC
  recommendation and ‘broad’ follows a more expansive definition. see
  `?rads.data::synthetic_chars` for details
- `injury_intent`: injury intent classification from the ICD-10-CM
  External Cause-of-Injury Matrix (e.g., ‘assault’, ‘unintentional’)
- `injury_mechanism`: injury mechanism classification from the ICD-10-CM
  External Cause-of-Injury Matrix (e.g., ‘fall’, ‘firearm’)
- `temperament`: a categorical ‘demographic’ indicator for practice
  stratification

This synthetic dataset is perfect for testing code before running
analyses on real data.

# chars_validate_data()

Before diving into analysis, it’s good practice to validate that your
CHARS dataset has the proper structure. The `chars_validate_data()`
function checks that your data contains all the required columns with
appropriate data types and values.

``` r
validated_chars <- chars_validate_data(ph.data = charsDT, 
                                       icdcol = 'diag1',
                                       icdcm_version = 10)
```

This function validates:

- Required columns exist: `seq_no`, `injury_nature_broad`,
  `injury_nature_narrow`, `injury_intent`, `injury_mechanism`, and the
  ICD-CM primary diagnosis column (e.g., `'diag1'`)
- `seq_no` contains unique values (one per patient-visit)
- Injury columns have appropriate data types (logical for nature
  columns, character for intent/mechanism)
- ICD codes are properly formatted
- Standard injury intent and mechanism categories are present (with
  informative messages if any are missing)

The function returns the validated data (with any necessary cleaning
applied to ICD codes) and is especially useful when working with custom
or external CHARS datasets.

# chars_icd_ccs()

`chars_icd_ccs()` takes two arguments:

- `ref_type`: specifies the hospital diagnosis descriptions that are of
  interest to you. Acceptable options include: ‘all’, ‘icdcm’,
  ‘superlevel’, ‘broad’, ‘midlevel’, & ‘detailed’.
- `icdcm_version`: specifies the ICD-CM version that you want to
  reference. Acceptable options include: 9 & 10, with 10 being the
  default.

Do not attempt to manually browse through `chars_icd_ccs()` … you will
lose your mind because it has more than 100,000 rows! Rather, use it to
identify the type of non-injury hospitalization of interest. The
structure is simple and (hopefully!) self-explanatory. Let’s take a look
at the first three rows as an example by typing `chars_icd_ccs()[1:3]`:

| icdcm_code | icdcm | superlevel | broad | midlevel | detailed | icdcm_version |
|:---|:---|:---|:---|:---|:---|---:|
| A00 | Cholera | Infectious diseases | Diseases of the digestive system | Intestinal infection | Intestinal infection | 10 |
| A000 | Cholera due to Vibrio cholerae 01, biovar cholerae | Infectious diseases | Diseases of the digestive system | Intestinal infection | Intestinal infection | 10 |
| A001 | Cholera due to Vibrio cholerae 01, biovar eltor | Infectious diseases | Diseases of the digestive system | Intestinal infection | Intestinal infection | 10 |

Teaching about [regular expression, a.k.a.
*regex*](https://stat.ethz.ch/R-manual/R-devel/library/base/html/regex.html)
and filtering is outside the bounds of this vignette. However, I imagine
you will usually want to use aggregated hospitalization data so I
encourage you to look at the unique values of ‘superlevel’, ‘broad’,
‘midlevel’, and ‘detailed’ data. For example, let’s examine the CCSR
broad categories with `chars_icd_ccs(ref_type = 'broad')`:

| broad | icdcm_version |
|:---|---:|
| Diseases of the digestive system | 10 |
| Certain infectious and parasitic diseases | 10 |
| Diseases of the genitourinary system | 10 |
| Diseases of the eye and adnexa | 10 |
| Diseases of the ear and mastoid process | 10 |
| Endocrine, nutritional and metabolic diseases | 10 |
| Diseases of the circulatory system | 10 |
| Diseases of the blood and blood-forming organs and certain disorders involving the immune mechanism | 10 |
| Dental diseases | 10 |
| Neoplasms | 10 |
| Diseases of the nervous system | 10 |
| Mental, behavioral and neurodevelopmental disorders | 10 |
| Factors influencing health status and contact with health services | 10 |
| Injury, poisoning and certain other consequences of external causes | 10 |
| Diseases of the musculoskeletal system and connective tissue | 10 |
| Diseases of the respiratory system | 10 |
| Diseases of the skin and subcutaneous tissue | 10 |
| Symptoms, signs and abnormal clinical and laboratory findings, not elsewhere classified | 10 |
| Pregnancy, childbirth and the puerperium | 10 |
| Certain conditions originating in the perinatal period | 10 |
| Congenital malformations, deformations and chromosomal abnormalities | 10 |
| External causes of morbidity | 10 |

# chars_icd_ccs_count()

`chars_icd_ccs_count()` allows the user to get CHARS counts by ICD-CM
code, ICD-CM description, or the ‘superlevel’, ‘broad’, ‘midlevel’, or
‘detailed’ categories. I provide examples of each of these below, in
order of decreasing granularity / specificity using hypertensive heart
disease as a case study. Here is the relevant row from
`chars_icd_ccs()`:

| icdcm_code | icdcm | superlevel | broad | midlevel | detailed | icdcm_version |
|:---|:---|:---|:---|:---|:---|---:|
| I110 | Hypertensive heart disease with heart failure | Chronic diseases | Diseases of the circulatory system | Hypertension | Hypertension | 10 |

However, before we begin, let’s review the possible arguments used by
`chars_icd_ccs_count()`:

- `ph.data`: the name of a person level data.table/data.frame of CHARS
  data with ICD-10-CM codes
- `icdcm_version`: specifies the ICD-CM version that you want to
  reference. Acceptable options include: 9 & 10, with 10 being the
  default.
- `icdcm`: the ICD-CM code of interest OR its description. It is case
  insensitive and partial strings are allowed.
- `superlevel`: ‘superlevel’ level descriptions that are of interest.
  Case insensitive and partial strings are allowed.
- `broad`: CCSR derived ‘broad’ level descriptions that are of interest.
  Case insensitive and partial strings are allowed.
- `midlevel`: ‘midlevel’ level descriptions that are of interest. Case
  insensitive and partial strings are allowed.
- `detailed`: CCSR derived ‘detailed’ level descriptions that are of
  interest. Case insensitive and partial strings are allowed.
- `icdcol`: the name of the column in `ph.data` that contains the
  ICD-10-CM codes. Default is `diag1`.
- `by`: identifies the variables by which you want to group (a.k.a.,
  stratify) the results.

## getting CHARS counts by ICD-10-CM code

``` r
  mycode <- chars_icd_ccs_count(ph.data = charsDT,
                                icdcm = 'I110')
```

| icdcm_desc                                    | hospitalizations |
|:----------------------------------------------|:-----------------|
| Hypertensive heart disease with heart failure | 0                |

## getting CHARS counts by ICD-10-CM description

``` r
  mydesc <- chars_icd_ccs_count(ph.data = charsDT,
                                icdcm = 'Hypertensive heart disease with heart failure')
```

| icdcm_desc                                    | hospitalizations |
|:----------------------------------------------|:-----------------|
| Hypertensive heart disease with heart failure | 0                |

These results are identical to searching by code because, for
hypertensive heart failure, there is a one-to-one match of description
to ICD-10-CM code.

## getting CHARS counts by `detailed` ICD-CM category

``` r
  mydetailed <- chars_icd_ccs_count(ph.data = charsDT,
                                    detailed = '^hypertension$')
```

| detailed_desc | hospitalizations |
|:--------------|:-----------------|
| Hypertension  | 111,997          |

## getting CHARS counts by `midlevel` ICD-CM category

``` r
  mymidlevel <- chars_icd_ccs_count(ph.data = charsDT,
                                    midlevel = '^hypertension$')
```

| midlevel_desc | hospitalizations |
|:--------------|:-----------------|
| Hypertension  | 116,726          |

## getting CHARS counts by `broad` ICD-CM category

``` r
  mybroad <- chars_icd_ccs_count(ph.data = charsDT,
                                 broad = 'Diseases of the circulatory system')
```

| broad_desc                         | hospitalizations |
|:-----------------------------------|:-----------------|
| Diseases of the circulatory system | 371,264          |

## getting CHARS counts by `superlevel` ICD-CM category

``` r
  mysuperlevel <- chars_icd_ccs_count(ph.data = charsDT,
                                      superlevel = 'Chronic diseases')
```

| superlevel_desc  | hospitalizations |
|:-----------------|:-----------------|
| Chronic diseases | 854,040          |

# chars_injury_matrix()

The `chars_injury_matrix()` function provides a handy reference of all
the `mechanism` and `intent` combinations that can be used with
`chars_injury_matrix_count()`. Here are the first 10 rows:

| mechanism    | intent        |
|:-------------|:--------------|
| any          | any           |
| any          | assault       |
| any          | intentional   |
| any          | legal         |
| any          | undetermined  |
| any          | unintentional |
| bites_stings | any           |
| bites_stings | assault       |
| bites_stings | intentional   |
| bites_stings | legal         |

If you just want to see a list of the available intents, type
`unique(chars_injury_matrix()[]$intent)`:

    [1] "any"           "assault"       "intentional"   "legal"        
    [5] "undetermined"  "unintentional"

Similarly, to see the available mechanisms, type
`unique(chars_injury_matrix()[]$mechanism)`:

     [1] "any"                      "bites_stings"            
     [3] "cut_pierce"               "drowning"                
     [5] "fall"                     "fire_burn"               
     [7] "firearm"                  "machinery"               
     [9] "motor_vehicle_nontraffic" "motor_vehicle_traffic"   
    [11] "mvt_motorcyclist"         "mvt_occupant"            
    [13] "mvt_other"                "mvt_pedal_cyclist"       
    [15] "mvt_pedestrian"           "mvt_unspecified"         
    [17] "natural_environmental"    "other_land_transport"    
    [19] "other_specified"          "other_transport"         
    [21] "overexertion"             "pedal_cyclist"           
    [23] "pedestrian"               "poisoning"               
    [25] "poisoning_drug"           "poisoning_nondrug"       
    [27] "struck_by_against"        "suffocation"             
    [29] "unspecified"             

# chars_injury_matrix_count()

The `chars_injury_matrix_count()` function is similar to the
`chars_icd_ccs_count()` function above, except that it counts injury
related hospitalizations. `chars_injury_matrix_count()` takes seven
potential arguments:

- `ph.data`: the name of a person level data.table/data.frame of CHARS
  data structured like `rads.data::synthetic_chars`. Note that the
  intents and mechanisms are pre-calculated so you will need to ensure
  `ph.data` has the relevant `injury_mechanism` and `injury_intent`
  columns.
- `intent`: the injury intent of interest. Partial strings are allowed.
  Use `'none'` or `'any'` to ignore intent and return “Any intent”. Use
  `'*'` (the default wildcard) to return all possible intents.
- `mechanism`: the injury mechanism of interest. Partial strings are
  allowed. Use `'none'` or `'any'` to ignore mechanism and return “Any
  mechanism”. Use `'*'` (the default wildcard) to return all possible
  mechanisms.
- `by`: identifies the variables by which you want to group (a.k.a.,
  stratify) the results.
- `def`: acceptable values are ‘narrow’ or ‘broad’. It specifies whether
  you want to use the CDC’s recommended ‘narrow’ approach, which
  requires that the **principal diagnosis** of an injury hospitalization
  be a nature-of-injury ICD-10-CM code. Or, alternatively, the ‘broad’
  definition that searches all available diagnosis fields on the
  hospital discharge record.
- `primary_ecode`: logical (T\|F) specifying whether to limit the
  analysis to using just the primary ecode (i.e., the `injury_ecode`
  variable), rather than all available ecodes. The vast majority of the
  time you will want to keep the default setting of
  `primary_ecode = TRUE`.

## Specifying a single intent and ignoring the mechanism

``` r
  mat1 <- chars_injury_matrix_count(ph.data = charsDT,
                                    intent = 'assault',
                                    mechanism = 'none')
```

| mechanism     | intent  | hospitalizations |
|:--------------|:--------|-----------------:|
| Any mechanism | assault |               37 |

## Specifying more than one intent and ignoring the mechanism

``` r
  mat2 <- chars_injury_matrix_count(ph.data = charsDT,
                                    intent = 'assault|undetermined',
                                    mechanism = 'none')
```

| mechanism     | intent       | hospitalizations |
|:--------------|:-------------|-----------------:|
| Any mechanism | assault      |               37 |
| Any mechanism | undetermined |                0 |

Note that you can also specify more than one intent or mechanism using a
vector with separated values.

``` r
  mat2.alt <- chars_injury_matrix_count(ph.data = charsDT,
                                        intent = c('assault', 'undetermined'),
                                        mechanism = 'none')
```

| mechanism     | intent       | hospitalizations |
|:--------------|:-------------|-----------------:|
| Any mechanism | assault      |               37 |
| Any mechanism | undetermined |                0 |

## Specifying a single mechanism and ignoring the intent

``` r
  mat3 <- chars_injury_matrix_count(ph.data = charsDT,
                                    intent = 'none',
                                    mechanism = 'motor_vehicle_traffic')
```

| mechanism             | intent     | hospitalizations |
|:----------------------|:-----------|-----------------:|
| motor_vehicle_traffic | Any intent |             1506 |

## What happens if you specify ‘none’ or ‘any’ for both the mechanism and intent?

You get hospitalizations due to any injury.

``` r
  mat4 <- chars_injury_matrix_count(ph.data = charsDT,
                                    intent = 'none',
                                    mechanism = 'none')
```

| mechanism     | intent     | hospitalizations |
|:--------------|:-----------|:-----------------|
| Any mechanism | Any intent | 79,961           |

## What happens if you don’t specify the mechanism and intent?

You get every possible combination of mechanism and intent. Let’s look
at just the top 10 for convenience.

``` r
  mat5 <- chars_injury_matrix_count(ph.data = charsDT)[1:10]
```

| mechanism     | intent        | hospitalizations |
|:--------------|:--------------|:-----------------|
| Any mechanism | Any intent    | 79,961           |
| Any mechanism | assault       | 37               |
| Any mechanism | intentional   | 5,488            |
| Any mechanism | legal         | 0                |
| Any mechanism | undetermined  | 0                |
| Any mechanism | unintentional | 74,436           |
| bites_stings  | Any intent    | 0                |
| bites_stings  | assault       | 0                |
| bites_stings  | intentional   | 0                |
| bites_stings  | legal         | 0                |

## How different are the `narrow` and `broad` definitions?

``` r
  mat6 <- chars_injury_matrix_count(ph.data = charsDT,
                                    intent = 'none',
                                    mechanism = 'none',
                                    def = 'narrow')

  mat7 <- chars_injury_matrix_count(ph.data = charsDT,
                                    intent = 'none',
                                    mechanism = 'none',
                                    def = 'broad')
  
  deftable <- rbind(cbind(def = 'narrow', mat6),
                    cbind(def = 'broad', mat7))
```

| def    | mechanism     | intent     | hospitalizations |
|:-------|:--------------|:-----------|:-----------------|
| narrow | Any mechanism | Any intent | 79,961           |
| broad  | Any mechanism | Any intent | 99,861           |

These tables show that there is a huge difference in the number of
hospitalizations, dependent upon the definition that you use. Unless you
have a specific rationale for changing it, please use the default in
your analyses (i.e., `def = 'narrow'`).

# Adding rows for zero hospitalizations

When you use `by`, `chars_icd_ccs_count()` and
`chars_injury_matrix_count()` add zero-count rows only for values that
appear somewhere in your data. For example, if nobody aged 12 is in
`ph.data` at all, age 12 has **no row** in the output. When you later
merge on population and calculate rates, the people aged 12 are silently
left out even though they had zero hospitalizations. The same
hospitalizations spread over fewer people give a rate that is too high.

Use `complete_counts()` to add the missing rows before merging on
population, e.g.,
`complete_counts(mycounts, counts = 'hospitalizations', age = 0:100)`.
See `?complete_counts` and the
[death_functions](https://github.com/PHSKC-APDE/rads/wiki/death_functions)
vignette for an example.

# Conclusion

We know this was a lot to process. The good news is that this vignette
isn’t going anywhere. If you remember (a) that this vignette exists and
(b) where to find it, you’ll be in good shape to take on standard CHARS
analyses in the future.

If you’ve read through this vignette and the corresponding help files
and are still confused, please feel free to reach out for assistance.
You may have found a bug, who knows? Good luck!

– *Updated December 18, 2026 (rads v2.1.0)*
