# Leading Causes of Hospitalization


## **Six Steps to Identifying the Leading Causes of Hospitalization**

### Some important notes before we begin

- In early 2024, APDE created a generalized reference table for
  categorizing ICD-9/10-CM codes
  (`kcitazrhpasqlprp16.azds.kingcounty.gov` \>\>
  `[hhs_analytics_workspace].[ref].[icdcm_codes]`). This table,
  accessible through `rads::chars_icd_ccs()`, was designed to ensure
  uniformity in analyzing claims data across various projects, including
  analyses of the leading causes of hospitalization.

- The [AHRQ](https://www.ahrq.gov/) sponsors the [Healthcare Cost and
  Utilization Project (HCUP)](https://hcup-us.ahrq.gov/), a
  Federal-State-Industry partnership which develops databases and
  software tools for health care data. HCUP developed the ‘[Clinical
  Classifications Software Refined
  (CCSR)](https://hcup-us.ahrq.gov/toolssoftware/ccsr/dxccsr.jsp) for
  ICD-10-CM diagnoses, which aggregates more than 70,000 ICD-10-CM
  diagnosis codes into over 530 clinically meaningful categories.’ The
  CCSR is the inspiration for the ‘CCS’ table available through
  `rads::chars_icd_ccs()` and `[ref].[icdcm_codes]`. As of April 16,
  2025, the CCS table provides the aggregation of 15,016 ICD-9-CM codes
  and 101,355 ICD-10-CM codes into 8 `superlevel`, 23 `broad` level, 177
  `midlevel`, and 516 `detailed` level categories.

- The CCS `detailed` level categorizations form the basis for our
  leading causes of hospitalization analyses because they most closely
  resemble those used in [AHRQ](https://www.ahrq.gov/) publications on
  the same topic (e.g., [this 2018
  report)](https://hcup-us.ahrq.gov/reports/statbriefs/sb277-Top-Reasons-Hospital-Stays-2018.pdf).
  However, when calculating the leading causes of hospitalization, there
  are two necessary modifications to the `detailed` categorization.
  First, consistent with AHRQ’s approach in examining ‘*non-maternal,
  non-neonatal inpatient stays*’, we omit all hospitalizations related
  to pregnancy and childbirth. Second, following historical discussions
  with our community partners, it was agreed that the *intent* of
  injuries holds more significance than the *mechanism*. Consequently,
  we employ an injury matrix to count injuries by their *intent*, and we
  exclude injuries from the main analysis to avoid duplicative counting.

- This is the protocol for the leading causes of *inpatient
  hospitalization.* You should ***NOT*** necessarily follow this
  protocol for leading causes of ED visits or customized claims
  analyses.

- Additional relevant information regarding analysis of hospitalization
  data may be available in the [APDE Analysis
  Guide](https://kc1.sharepoint.com/:w:/r/teams/DPH-APDEData/_layouts/15/Doc.aspx?sourcedoc=%7BA49D6E2C-6FF4-49E9-95D4-7AE7B2C34E5D%7D&file=APDE_Analysis_Guide.docx&action=default&mobileredirect=true).

- The [CHARS directory in the CHI
  repo](https://github.com/PHSKC-APDE/chi/tree/main/chars) has the code
  used to create the leading causes of hospitalization for CHNA / CHI.
  It is somewhat complex because of the various iterations needed for
  these projects. However, underneath the complexity, it *should* follow
  the structure described above.

### Overview

The code below provides an example of how to conduct a leading causes of
hospitalization analysis using RADS. For the sake of simplicity, we
limit the stratification to gender (female & male) for the years 2017 to
2021.

This protocol has six steps:

1.  Set up R

2.  Get data

3.  Get counts

4.  Merge population data onto counts

5.  Calculate age standardized rates

6.  Identify top 10 leading causes based on counts

## (1) Set up R

``` r
rm(list=ls())
library(rads)
library(data.table)
```

## (2) Get data

Pull the relevant years of inpatient data from SQL …

``` r
chars <- get_data_chars(year = 2017:2021, kingco = TRUE)
```

Split off the the chars data that will be used with
`rads::chars_injury_matrix_count()`

``` r
# Identify and save the external cause data
chars_injury <- chars[injury_nature_narrow == 1 &
                        !is.na(injury_intent) &
                        !is.na(injury_mechanism)]
```

Split off the the chars data that will be used with
`rads::chars_icd_ccs_count`

``` r
# Identify and save the non-external cause data
chars_non_injury <- chars[!(injury_nature_narrow == 1 &
                              !is.na(injury_intent) &
                              !is.na(injury_mechanism)) &
                            !is.na(diag1)] # cannot use without diagnosis code
```

## (3) Get counts

### Get counts irrespective of cause

``` r
counts_any <- chars[, .(hospitalizations = .N), 
                    .(chi_sex, chi_age)]

counts_any <- counts_any[, .(cause_category = 'All causes', 
                             cause = 'All causes', 
                             gender = chi_sex, 
                             age = chi_age, 
                             hospitalizations)]
```

### Get counts of external causes *by intent*

``` r
counts_intent <- rads::chars_injury_matrix_count(
  ph.data = chars_injury, 
  intent = '*', # all intents
  mechanism = 'none', # ignore mechanism
  group_by = c('chi_sex', 'chi_age'), 
  def = 'narrow', 
  primary_ecode = TRUE, 
  kingco = TRUE
)
```

Let’s confirm that we accounted for every external injury …

``` r
identical(
  as.integer(sum(counts_intent[mechanism == 'Any mechanism' & intent == 'Any intent']$hospitalizations)), 
  nrow(chars_injury)
)
```

    [1] TRUE

### Get counts of CCS `detailed` causes

First, generate the actual CCS `detailed` counts.

``` r
counts_ccs <- rads::chars_icd_ccs_count(
  ph.data = chars_non_injury,
  icdcm_version = 10,
  icdcm = NULL,
  detailed = '', # all possible detailed causes
  icdcol = 'diag1',
  group_by = c('chi_sex', 'chi_age'),
  kingco = TRUE,
  mykey = 'hhsaw'
)
```

Let’s confirm that we accounted for every non-injury hospitalization …

``` r
identical(
  as.integer(sum(counts_ccs$hospitalizations)), 
  nrow(chars_non_injury)
)
```

    [1] TRUE

Now, identify a vector of the ‘detailed’ causes of interest. There is no
need to exclude injury related causes from this vector because they were
excluded due to partitioning the data in Step 2.

``` r
# Get table of CCS detailed values that will be subset
detailed.causes <- unique(rads::chars_icd_ccs()[, .(superlevel, broad, midlevel, detailed)])

# Exclude birth (maternal & neonatal) related hospitalizations
detailed.causes <- detailed.causes[superlevel != 'Pregnancy or birth complications'] 

# Create a vector of detailed causes
detailed.causes <- detailed.causes$detailed
```

Finally, subset the CCS counts to the `detailed` causes of interest

``` r
counts_ccs <- counts_ccs[detailed_desc %in% detailed.causes]
```

### Combine counts

``` r
# Merge on superlevel designation
counts_ccs <- merge(counts_ccs, 
                    unique(rads::chars_icd_ccs()[, .(detailed, superlevel)]), 
                    by.x = 'detailed_desc', by.y = 'detailed', 
                    all.x = TRUE, all.y = FALSE)

# Tidy CCS table
counts_ccs <- counts_ccs[, .(cause_category = superlevel, 
                             cause = detailed_desc, 
                             gender = chi_sex, 
                             age = chi_age, 
                             hospitalizations)]

# Tidy external cause intent table
counts_intent <- counts_intent[, .(cause_category = 'Injuries', 
                                   cause = intent, 
                                   gender = chi_sex, 
                                   age = chi_age, 
                                   hospitalizations)]
counts_intent <- counts_intent[cause != 'Any intent'] 

# Append CCS & intent count tables
counts <- rbind(counts_any, 
                counts_ccs, 
                counts_intent)

# Drop if missing gender because cannot merge with population
counts <- counts[!is.na(gender)]

# Drop if missing age because cannot be used for age standardization
counts <- counts[!is.na(age)]

# Make sure age is an integer for merging with population
counts[, age := as.integer(age)] 
```

Take a peek at the final counts table …

``` r
head(counts[hospitalizations >= 10]); tail(counts[hospitalizations >= 10])
```

| cause_category | cause      | gender | age | hospitalizations |
|:---------------|:-----------|:-------|----:|-----------------:|
| All causes     | All causes | Male   |   0 |            73910 |
| All causes     | All causes | Female |   0 |            69644 |
| All causes     | All causes | Female |  39 |             6826 |
| All causes     | All causes | Female |  81 |             5124 |
| All causes     | All causes | Male   |  48 |             3763 |
| All causes     | All causes | Female |  29 |            10540 |

| cause_category | cause         | gender | age | hospitalizations |
|:---------------|:--------------|:-------|----:|-----------------:|
| Injuries       | unintentional | Male   |  95 |               87 |
| Injuries       | unintentional | Male   |  96 |               76 |
| Injuries       | unintentional | Male   |  97 |               70 |
| Injuries       | unintentional | Male   |  98 |               38 |
| Injuries       | unintentional | Male   |  99 |               21 |
| Injuries       | unintentional | Male   | 100 |               30 |

### Ensure the count table has a row for every permutation of factors

When you generated `counts_any` above, there was no guarantee that you
had a count for *every* age and gender. The code below will ensure that
our count table has every possible logical combination of our
categorical variables with `hospitalizations == 0` when there were no
events.

``` r
# Get unique components for creation of dummy table
category_cause <- unique(counts[, .(cause_category, cause)]) 
gender_age <- CJ(gender = unique(counts$gender), age = 0:100) 

# Generate the dummy table
dummy <- merge(category_cause[, constant := 1], 
               gender_age[, constant := 1], 
               by = 'constant', # constant will merge all rows
               all = TRUE, 
               allow.cartesian = TRUE)[, constant := NULL]

# Merge counts onto the dummy table
counts <- merge(dummy, 
                counts, 
                by = c('cause_category', 'cause', 'gender', 'age'),
                all = TRUE)

# Fill in any NA hospitalization values with 0
counts[is.na(hospitalizations), hospitalizations := 0]
```

## (4) Merge corresponding population onto the count data

Be sure that your call to `rads::get_population` provides the same years
and demographic strata that you have in your death counts!

Also ***remember that King County in CHARS data is defined by truncated
ZIP codes (980## and 981##)*** and the population denominator should be
defined the same way.

``` r
# Get ZIP code level population data
pop <- get_population(kingco = FALSE,
                      years = 2017:2021,
                      geo_type = 'zip', 
                      group_by = c('ages', 'genders'))

# Subset to ZIP that begin with 980/981
pop <- pop[grepl('^980|^981', geo_id)]

# Sum the population across all these ZIP codes by gender and age
pop <- pop[, .(pop = sum(pop)), .(gender, age)]

# Merge the population data onto the count data
combo <- merge(counts, 
               pop, 
               by = c('age', 'gender'), 
               all = TRUE)
```

## (5) Calculate age standardized rates

``` r
rates <- rads::age_standardize(
  ph.data = combo, 
  my.count = 'hospitalizations', 
  my.pop = 'pop', 
  group_by = c('gender', 'cause', 'cause_category')
)
rates <- rates[, reference_pop := NULL]
```

Take a peek at the rates …

``` r
head(rates)
```

| gender | cause | cause_category | count | pop | crude.rate | crude.lci | crude.uci | adj.rate | adj.lci | adj.uci |
|:---|:---|:---|---:|---:|---:|---:|---:|---:|---:|---:|
| Female | All causes | All causes | 524205 | 6399249 | 8191.66 | 8169.50 | 8213.87 | 7838.84 | 7817.21 | 7860.53 |
| Female | Alcohol-related disorders | Behavioral health disorders | 3652 | 6397427 | 57.09 | 55.25 | 58.97 | 52.19 | 50.49 | 53.94 |
| Female | Anxiety and fear-related disorders | Behavioral health disorders | 422 | 6397427 | 6.60 | 5.98 | 7.26 | 7.05 | 6.38 | 7.77 |
| Female | Bipolar and related disorders | Behavioral health disorders | 5330 | 6397427 | 83.31 | 81.09 | 85.58 | 81.06 | 78.87 | 83.31 |
| Female | Cannabis-related disorders | Behavioral health disorders | 75 | 6397427 | 1.17 | 0.92 | 1.47 | 1.19 | 0.93 | 1.50 |
| Female | Depressive disorders | Behavioral health disorders | 9091 | 6397427 | 142.10 | 139.20 | 145.06 | 150.70 | 147.57 | 153.89 |

## (6) Identify leading causes based on RATES (using random ties method)

:bangbang: Prior to 2023 APDE ranked leading causes based on COUNTS.
However, DOH’s change to providing truncated ZIP codes inflates the
counts because the ZIP codes we use to define the county are known to
span into some adjoining counties. We therefore rank the causes of
hospitalization by RATES.

``` r
# Create ranking (minus one, because want 'All causes' to have a rank of zero)
ranking <- rates[, ranking := frank(-adj.rate, ties.method = 'dense') -1, 
                 .(gender)]

# Keep top 10 rankings
ranking <- ranking[ranking %in% 0:10]

# Sort the data by gender and ranking
setorder(ranking, gender, ranking)

# Keep the columns of interest
ranking <- ranking[, .(gender, 
                       ranking, 
                       cause_category, 
                       cause, 
                       count,  
                       rate = adj.rate, 
                       rate_lower = adj.lci, 
                       rate_upper = adj.uci)]

# Replace the count with NA to prevent misinterpretation
ranking[, count := NA]
```

View the top three leading causes of hospitalization by gender …

``` r
print(ranking[, .SD[1:4], gender])
```

| gender | ranking | cause_category | cause | count | rate | rate_lower | rate_upper |
|:---|---:|:---|:---|---:|---:|---:|---:|
| Female | 0 | All causes | All causes | NA | 7838.84 | 7817.21 | 7860.53 |
| Female | 1 | Infectious diseases | Septicemia | NA | 369.97 | 365.49 | 374.49 |
| Female | 2 | Injuries | unintentional | NA | 260.63 | 256.88 | 264.43 |
| Female | 3 | Chronic diseases | Hypertension | NA | 246.02 | 242.38 | 249.71 |
| Male | 0 | All causes | All causes | NA | 6473.26 | 6452.67 | 6493.89 |
| Male | 1 | Infectious diseases | Septicemia | NA | 474.24 | 468.72 | 479.82 |
| Male | 2 | Injuries | unintentional | NA | 302.37 | 297.94 | 306.85 |
| Male | 3 | Chronic diseases | Hypertension | NA | 220.42 | 216.57 | 224.32 |

## :star2: Finished!

– *\`Updated April 16, 2025 (rads v1.3.5)*
