# Leading Causes of Hospitalization


## Six Steps to Identifying the Leading Causes of Hospitalization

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
  `rads::chars_icd_ccs()` and `[ref].[icdcm_codes]`. As of December 15,
  2026, the CCS table provides the aggregation of 15,016 ICD-9-CM codes
  and 102,032 ICD-10-CM codes into 8 `superlevel`, 22 `broad` level, 179
  `midlevel`, and 525 `detailed` level categories.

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

- The [CHI Leading Causes of Hospitalization
  visualization](https://tableaupub.kingcounty.gov/t/Public/views/LeadingcausesofhospitalizationKingCounty/Table)
  shows an example of the type of output created by following the
  methodology below.

### Overview

The code below provides an example of how to conduct a leading causes of
hospitalization analysis using RADS.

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

For this example, let’s use the synthetic data from the
[`rads.data`](https://github.com/PHSKC-APDE/rads.data) package …

``` r
chars <- rads.data::synthetic_chars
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
                      .(sex, age)]

counts_any <- counts_any[, .(cause_category = 'All causes', 
                             cause = 'All causes', 
                             gender = sex, 
                             age = age, 
                             hospitalizations)]
```

### Get counts of external causes *by intent*

``` r
counts_intent <- rads::chars_injury_matrix_count(
  ph.data = chars_injury, 
  intent = '*', # all intents
  mechanism = 'none', # ignore mechanism
  by = c('sex', 'age'), 
  def = 'narrow', 
  primary_ecode = TRUE
)
```

Let’s confirm that we accounted for every external injury …

``` r
identical(
  as.integer(sum(counts_intent[mechanism == 'Any mechanism' & 
                                 intent == 'Any intent']$hospitalizations)), 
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
  by = c('sex', 'age')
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

Now, identify a vector of the CSS ‘detailed’ causes of interest. There
is no need to exclude injury related causes from this vector because
they were excluded due to partitioning the data in Step 2.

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
                    by.x = 'detailed_desc', 
                    by.y = 'detailed', 
                    all.x = TRUE, 
                    all.y = FALSE)

# Tidy CCS table
counts_ccs <- counts_ccs[, .(cause_category = superlevel, 
                             cause = detailed_desc, 
                             gender = sex, 
                             age = age, 
                             hospitalizations)]

# Tidy external cause intent table
counts_intent <- counts_intent[, .(cause_category = 'Injuries', 
                                   cause = intent, 
                                   gender = sex, 
                                   age = age, 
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
| All causes     | All causes | Female |  41 |             9132 |
| All causes     | All causes | Female |  71 |            18114 |
| All causes     | All causes | Male   |  79 |            16616 |
| All causes     | All causes | Female |  55 |             9018 |
| All causes     | All causes | Male   |  73 |            19803 |
| All causes     | All causes | Male   |  37 |             5579 |

| cause_category | cause         | gender | age | hospitalizations |
|:---------------|:--------------|:-------|----:|-----------------:|
| Injuries       | unintentional | Male   |  95 |              255 |
| Injuries       | unintentional | Male   |  96 |              264 |
| Injuries       | unintentional | Male   |  97 |              219 |
| Injuries       | unintentional | Male   |  98 |              258 |
| Injuries       | unintentional | Male   |  99 |              231 |
| Injuries       | unintentional | Male   | 100 |              271 |

### Ensure the count table has a row for every permutation of factors

When you generated `counts_any` above, there was no guarantee that you
had a count for *every* age and gender. The code below will ensure that
our count table has every possible logical combination of our
categorical variables with `hospitalizations == 0` when there were no
events.

``` r
# Keep pairs of cause_category and cause
category_cause <- unique(counts[, .(cause_category, cause)])

# Create a complete table
counts <- rads::complete_counts(counts[, .(hospitalizations, age, gender, cause)], 
                                counts = 'hospitalizations')

# Merge cause category back onto counts
counts <- merge(category_cause, 
                counts, 
                by = 'cause', 
                all = T)
```

## (4) Merge corresponding population onto the count data

Be sure that your population data provides the same years and
demographic strata that you have in your death counts!

``` r
# Get population denominator
pop <- rads.data::synthetic_population

pop <- pop[year %in% chars$year]

pop <- pop[, .(pop = sum(pop)), .(age, gender)]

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
  by = c('gender', 'cause', 'cause_category')
)
rates <- rates[, reference_pop := NULL]
```

Take a peek at the rates …

``` r
head(rates)
```

| gender | cause | cause_category | count | pop | crude.rate | crude.lci | crude.uci | adj.rate | adj.lci | adj.uci |
|:---|:---|:---|---:|---:|---:|---:|---:|---:|---:|---:|
| Female | Abdominal hernia | Not classified | 6077 | 19709498 | 30.8329 | 30.0625 | 31.6180 | 24.1004 | 23.4820 | 24.7338 |
| Female | Abdominal pain and other digestive/abdomen signs and symptoms | Not classified | 1216 | 19709498 | 6.1696 | 5.8277 | 6.5264 | 5.3501 | 5.0444 | 5.6718 |
| Female | Abnormal findings without diagnosis | Not classified | 774 | 19709498 | 3.9270 | 3.6552 | 4.2137 | 2.8798 | 2.6770 | 3.0972 |
| Female | Acute and unspecified renal failure | Chronic diseases | 14791 | 19709498 | 75.0450 | 73.8404 | 76.2644 | 56.4016 | 55.4808 | 57.3367 |
| Female | Acute bronchitis | Infectious diseases | 295 | 19709498 | 1.4967 | 1.3308 | 1.6777 | 1.9000 | 1.6877 | 2.1319 |
| Female | Acute hemorrhagic cerebrovascular disease | Chronic diseases | 3825 | 19709498 | 19.4069 | 18.7967 | 20.0319 | 15.0609 | 14.5771 | 15.5596 |

## (6) Identify leading causes based on COUNTS (unless you work for PHSKC)

:bangbang: Prior to 2023 PHSKC APDE ranked leading causes based on
COUNTS. However, DOH’s change to providing truncated ZIP codes inflates
the counts because the ZIP codes we use to define the county are known
to span into some adjoining counties. Since King County counts are
approximations, we therefore rank the causes of hospitalization by RATES
when performing our true analyses.

``` r
# Create ranking (minus one, because want 'All causes' to have a rank of zero)
ranking <- rates[, ranking := frank(-count, ties.method = 'dense') -1, 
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
```

View the top three leading causes of hospitalization by gender …

``` r
print(ranking[, .SD[1:4], gender])
```

| gender | ranking | cause_category | cause | count | rate | rate_lower | rate_upper |
|:---|---:|:---|:---|---:|---:|---:|---:|
| Female | 0 | All causes | All causes | 1223785 | 5790.2281 | 5779.6636 | 5800.8090 |
| Female | 1 | Infectious diseases | Septicemia | 95374 | 393.2127 | 390.6527 | 395.7877 |
| Female | 2 | Chronic diseases | Hypertension | 62560 | 268.4956 | 266.3479 | 270.6587 |
| Female | 3 | Injuries | unintentional | 42708 | 163.2546 | 161.6895 | 164.8341 |
| Male | 0 | All causes | All causes | 904579 | 4385.4145 | 4376.1455 | 4394.6998 |
| Male | 1 | Infectious diseases | Septicemia | 102108 | 470.7166 | 467.7694 | 473.6795 |
| Male | 2 | Chronic diseases | Hypertension | 49437 | 229.0681 | 227.0071 | 231.1449 |
| Male | 3 | Injuries | unintentional | 31728 | 150.7544 | 149.0649 | 152.4598 |

## :star2: Finished!

– *Updated December 15, 2026 (rads v2.1.0)*
