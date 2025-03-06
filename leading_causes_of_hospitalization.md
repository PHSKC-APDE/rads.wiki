
## **Six Steps to Identifying the Leading Causes of Hospitalization**

### Some important notes before we begin

-   In early 2024, APDE created a generalized reference table for
    categorizing ICD-9/10-CM codes
    (`kcitazrhpasqlprp16.azds.kingcounty.gov` \>\>
    `[hhs_analytics_workspace].[ref].[icdcm_codes]`). This table,
    accessible through `rads::chars_icd_ccs()`, was designed to ensure
    uniformity in analyzing claims data across various projects,
    including analyses of the leading causes of hospitalization.

-   The [AHRQ](https://www.ahrq.gov/) sponsors the [Healthcare Cost and
    Utilization Project (HCUP)](https://hcup-us.ahrq.gov/), a
    Federal-State-Industry partnership which develops databases and
    software tools for health care data. HCUP developed the '[Clinical
    Classifications Software Refined
    (CCSR)](https://hcup-us.ahrq.gov/toolssoftware/ccsr/dxccsr.jsp) for
    ICD-10-CM diagnoses, which aggregates more than 70,000 ICD-10-CM
    diagnosis codes into over 530 clinically meaningful categories.' The
    CCSR is the inspiration for the 'CCS' table available through
    `rads::chars_icd_ccs()` / `[ref].[icdcm_codes]`. As of March 06,
    2025, the CCS table provides the aggregation of 15,016 ICD-9-CM
    codes and 101,355 ICD-10-CM codes into 8 `superlevel`, 23 `broad`
    level, 177 `midlevel`, and 516 `detailed` level categories.

-   The CCS `detailed` level categorizations form the basis for our
    leading causes of hospitalization analyses because they most closely
    resemble those used in [AHRQ](https://www.ahrq.gov/) publications on
    the same topic (e.g., [this 2018
    report)](https://hcup-us.ahrq.gov/reports/statbriefs/sb277-Top-Reasons-Hospital-Stays-2018.pdf).
    However, when calculating the leading causes of hospitalization,
    there are two necessary modifications to the `detailed`
    categorization. First, consistent with AHRQ's approach in examining
    '*non-maternal, non-neonatal inpatient stays*', we omit all
    hospitalizations related to pregnancy and childbirth. Second,
    following historical discussions with our community partners, it was
    agreed that the *intent* of injuries holds more significance than
    the *mechanism*. Consequently, we employ an injury matrix to count
    injuries by their *intent*, and we exclude injuries from the main
    analysis to avoid duplicative counting.

-   This is the protocol for the leading causes of *inpatient
    hospitalization.* You should ***NOT*** necessarily follow this
    protocol for leading causes of ED visits or customized claims
    analyses.

-   Additional relevant information regarding analysis of
    hospitalization data may be available in the [APDE Analysis
    Guide](https://kc1.sharepoint.com/:w:/r/teams/DPH-APDEData/_layouts/15/Doc.aspx?sourcedoc=%7BA49D6E2C-6FF4-49E9-95D4-7AE7B2C34E5D%7D&file=APDE_Analysis_Guide.docx&action=default&mobileredirect=true).

-   The [CHARS directory in the CHI
    repo](https://github.com/PHSKC-APDE/chi/tree/main/chars) has the
    code used to create the leading causes of death for CHNA / CHI. It
    is somewhat complex because of the various iterations needed for
    these projects. However, underneath the complexity, it *should*
    follow the structure described above.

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

::: cell
``` {.r .cell-code}
rm(list=ls())
library(rads)
library(data.table)
```
:::

## (2) Get data

Pull the relevant years of inpatient data from SQL ...

::: cell
``` {.r .cell-code}
chars <- get_data_chars(year = 2017:2021, kingco = TRUE)
```
:::

Split off the the chars data that will be used with
`rads::chars_injury_matrix_count()`

::: cell
``` {.r .cell-code}
# Identify and save the external cause data
chars_injury <- chars[injury_nature_narrow == 1 &
                        !is.na(injury_intent) &
                        !is.na(injury_mechanism)]
```
:::

Split off the the chars data that will be used with
`rads::chars_icd_ccs_count`

::: cell
``` {.r .cell-code}
# Identify and save the non-external cause data
chars_non_injury <- chars[!(injury_nature_narrow == 1 &
                              !is.na(injury_intent) &
                              !is.na(injury_mechanism))]
```
:::

## (3) Get counts

### Get counts irrespective of cause

::: cell
``` {.r .cell-code}
counts_any <- chars[, .(hospitalizations = .N), 
                    .(chi_sex, chi_age)]

counts_any <- counts_any[, .(cause_category = 'All causes', 
                             cause = 'All causes', 
                             gender = chi_sex, 
                             age = chi_age, 
                             hospitalizations)]
```
:::

### Get counts of external causes *by intent*

::: cell
``` {.r .cell-code}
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
:::

Let's confirm that we accounted for every external injury ...

:::: cell
``` {.r .cell-code}
identical(
  as.integer(sum(counts_intent[mechanism == 'Any mechanism' & intent == 'Any intent']$hospitalizations)), 
  nrow(chars_injury)
)
```

::: {.cell-output .cell-output-stdout}
    [1] TRUE
:::
::::

### Get counts of CCS `detailed` causes

First, generate the actual CCS `detailed` counts.

::: cell
``` {.r .cell-code}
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
:::

Let's confirm that we accounted for every non-injury hospitalization ...

:::: cell
``` {.r .cell-code}
identical(
  as.integer(sum(counts_ccs$hospitalizations)), 
  nrow(chars_non_injury)
)
```

::: {.cell-output .cell-output-stdout}
    [1] TRUE
:::
::::

Now, identify a vector of the 'detailed' causes of interest. There is no
need to exclude injury related causes from this vector because they were
excluded due to partitioning the data in Step 2.

::: cell
``` {.r .cell-code}
# Get table of CCS detailed values that will be subset
detailed.causes <- unique(rads::chars_icd_ccs()[, .(superlevel, broad, midlevel, detailed)])

# Exclude birth (maternal & neonatal) related hospitalizations
detailed.causes <- detailed.causes[superlevel != 'Pregnancy or birth complications'] 

# Create a vector of detailed causes
detailed.causes <- detailed.causes$detailed
```
:::

Finally, subset the CCS counts to the `detailed` causes of interest

::: cell
``` {.r .cell-code}
counts_ccs <- counts_ccs[detailed_desc %in% detailed.causes]
```
:::

### Combine counts

::: cell
``` {.r .cell-code}
# Tidy CCS table
counts_ccs <- merge(counts_ccs, 
                    unique(rads::chars_icd_ccs()[, .(detailed, superlevel)]), # merge on superlevel
                    by.x = 'detailed_desc', by.y = 'detailed', 
                    all.x = TRUE, all.y = FALSE)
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

# Make sure age is an integer for merging with population
counts[, age := as.integer(age)] 
```
:::

Take a peek at the final counts table ...

::: cell
``` {.r .cell-code}
head(counts[hospitalizations >= 10]); tail(counts[hospitalizations >= 10])
```
:::

::::: cell
::: cell-output-display
  cause_category   cause        gender     age   hospitalizations
  ---------------- ------------ -------- ----- ------------------
  All causes       All causes   Male         0              64276
  All causes       All causes   Female       0              60547
  All causes       All causes   Male        34               2358
  All causes       All causes   Male        61               5967
  All causes       All causes   Male        26               1799
  All causes       All causes   Male        63               5865
:::

::: cell-output-display
  cause_category   cause           gender     age   hospitalizations
  ---------------- --------------- -------- ----- ------------------
  Injuries         unintentional   Male        95                 84
  Injuries         unintentional   Male        96                 71
  Injuries         unintentional   Male        97                 59
  Injuries         unintentional   Male        98                 37
  Injuries         unintentional   Male        99                 17
  Injuries         unintentional   Male       100                 30
:::
:::::

### Ensure the count table has a row for every permutation of factors

When you generated `counts_any` above, there was no guarantee that you
had a count for *every* age and gender. The code below will ensure that
our count table has every possible logical combination of our
categorical variables with `hospitalizations == 0` when there were no
events.

::: cell
``` {.r .cell-code}
# Get unique components for creation of dummy table
category_cause <- unique(counts[, .(cause_category, cause)]) 
gender_age <- CJ(gender = unique(counts$gender), age = 0:100) # cross join gender & age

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
:::

## (4) Merge corresponding population onto the count data

Be sure that your call to rads::get_population provides the same years
and demographic strata that you have in your death counts!

::: cell
``` {.r .cell-code}
# Get corresponding population
pop <- get_population(years = 2017:2021, group_by = c('genders', 'ages'))
pop <- pop[, .(pop, age, gender)]

# Merge the population data onto the count data
combo <- merge(counts, 
               pop, 
               by = c('age', 'gender'), 
               all = TRUE)
```
:::

## (5) Calculate age standardized rates

::: cell
``` {.r .cell-code}
rates <- rads::age_standardize(
  ph.data = combo, 
  my.count = 'hospitalizations', 
  my.pop = 'pop', 
  group_by = c('gender', 'cause', 'cause_category')
)
rates <- rates[, reference_pop := NULL]
```
:::

Take a peek at the rates ...

::: cell
``` {.r .cell-code}
head(rates[count >= 10])
```
:::

:::: cell
::: cell-output-display
  -----------------------------------------------------------------------------------------------------------------------------------
  gender   cause              cause_category      count       pop   crude.rate   crude.lci   crude.uci   adj.rate   adj.lci   adj.uci
  -------- ------------------ ---------------- -------- --------- ------------ ----------- ----------- ---------- --------- ---------
  Female   All causes         All causes         457945   5555437      8243.19     8219.33     8267.10    7888.88   7865.59   7912.23

  Female   Alcohol-related    Behavioral           3170   5553697        57.08       55.11       59.10      52.28     50.45     54.16
           disorders          health disorders                                                                              

  Female   Anxiety and        Behavioral            361   5553697         6.50        5.85        7.21       6.94      6.23      7.71
           fear-related       health disorders                                                                              
           disorders                                                                                                        

  Female   Bipolar and        Behavioral           4700   5553697        84.63       82.23       87.08      81.78     79.42     84.20
           related disorders  health disorders                                                                              

  Female   Cannabis-related   Behavioral             68   5553697         1.22        0.95        1.55       1.24      0.96      1.58
           disorders          health disorders                                                                              

  Female   Depressive         Behavioral           7886   5553697       142.00      138.88      145.16     149.20    145.87    152.59
           disorders          health disorders                                                                              
  -----------------------------------------------------------------------------------------------------------------------------------
:::
::::

## (6) Identify leading causes based on COUNTS (using random ties method)

::: cell
``` {.r .cell-code}
# Create ranking (minus one, because want 'All causes' to have a rank of zero)
ranking <- rates[, ranking := frank(-count, ties.method = 'dense') -1, .(gender)]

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
:::

View the top three leading causes of hospitalization by gender ...

::: cell
``` {.r .cell-code}
print(ranking[count >= 10, .SD[1:4], gender])
```
:::

:::: cell
::: cell-output-display
  ------------------------------------------------------------------------------------------------
  gender     ranking cause_category   cause              count      rate   rate_lower   rate_upper
  -------- --------- ---------------- --------------- -------- --------- ------------ ------------
  Female           0 All causes       All causes        457945   7888.88      7865.59      7912.23

  Female           1 Infectious       Septicemia         23684    379.21       374.33       384.15
                     diseases                                                         

  Female           2 Injuries         unintentional      16796    267.61       263.51       271.76

  Female           3 Chronic diseases Hypertension       15843    252.01       248.05       256.02

  Male             0 All causes       All causes        348097   6565.31      6543.05      6587.63

  Male             1 Infectious       Septicemia         26244    484.89       478.89       490.96
                     diseases                                                         

  Male             2 Injuries         unintentional      16720    311.65       306.83       316.54

  Male             3 Chronic diseases Hypertension       11950    231.02       226.79       235.32
  ------------------------------------------------------------------------------------------------
:::
::::

## :star2: Finished!

-- *Updated March 06, 2025*
