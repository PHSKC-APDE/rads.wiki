# Utility Functions


# Introduction

The `rads` package includes a suite of small utility functions designed
to simplify common data manipulation tasks and accelerate analysis
workflows.

The core utility functions we’ll cover in this vignette are:

- [`bin_age()`](#bin_age): Bin single-year ages into the age categories
  used for age-standardization
- [`calc_age()`](#calc_age): Calculate age based on two dates
- [`convert_to_date()`](#convert_to_date): Convert various formats to
  Date objects
- [`create_dictionary()`](#create_dictionary): Generate a comprehensive
  data dictionary for a data.table or data.frame
- [`data_modeler()`](#data_modeler): Create uncorrelated data and code
  that recreates data for sharing publicly
- [`format_time()`](#format_time-and-format_time_simple): Format numeric
  values into human-readable time chunks
- [`format_time_simple()`](#format_time-and-format_time_simple): Format
  numeric values into a single time chunk
- [`multi_t_test()`](#multi_t_test): Perform t-tests for multiple
  comparisons with aggregate estimates
- [`round2()`](#round2): Improved rounding function
- [`string_clean()`](#string_clean): Clean string and factor columns
- [`std_error()`](#std_error): Calculate standard error of the mean
- [`substrRight()`](#substrright): Extract substring from the right

Let’s explore each of these functions with examples to demonstrate their
usage and benefits.

# Setting up the environment

First, let’s load the necessary packages:

``` r
library(rads)
library(data.table)
```

# Functions

## bin_age()

`age_standardize()` will automatically bin ages to align with those in a
reference population. However, *if* you ever find yourself needing to
manually create age bins, `bin_age()` will be your friend. `bin_age()`
collapses single-year ages into the `agecat` bins used for
age-standardization, either matching a standard reference population
(see `list_ref_pop()` and `get_ref_pop()`) or a custom set of
user-supplied age bins. It is the same binning logic that
`age_standardize()` uses internally when `collapse = TRUE`. If neither
`ref.popname` nor `cuts` is specified, `bin_age()` defaults to the same
reference population that `age_standardize()` uses by default: “2000
U.S. Std Population (11 age groups)”.

### Binning to a standard reference population

``` r
ages <- data.table(age = c(0, 2, 7, 22, 48, 63, 91))
ages[, agecat := bin_age(age, ref.popname = "2000 U.S. Std Population (11 age groups)")]
head(ages)
```

| age | agecat      |
|----:|:------------|
|   0 | 0           |
|   2 | 1-4 years   |
|   7 | 5-14 years  |
|  22 | 15-24 years |
|  48 | 45-54 years |
|  63 | 55-64 years |

Because the bins and `agecat` labels come directly from `get_ref_pop()`,
the resulting `agecat` values are guaranteed to align with the standard
population that will later be used in `age_standardize()`.

### Binning to custom age bins

If none of the standard reference populations fit your analysis, supply
your own bin starting points via `cuts`. The largest value becomes the
start of an open-ended top bin:

``` r
ages[, agecat_custom := bin_age(age, cuts = c(0, 18, 65))]
head(ages)
```

| age | agecat      | agecat_custom |
|----:|:------------|:--------------|
|   0 | 0           | 0-17          |
|   2 | 1-4 years   | 0-17          |
|   7 | 5-14 years  | 0-17          |
|  22 | 15-24 years | 18-64         |
|  48 | 45-54 years | 18-64         |
|  63 | 55-64 years | 18-64         |

`ref.popname` and `cuts` cannot both be specified. Ages younger than the
youngest bin (as well as `NA` ages) cannot be assigned to a bin and are
returned as `NA` with a warning. This is a useful signal that your
`cuts` (or age data) may have issues.

## calc_age()

The `calc_age()` function calculates age in years based on two dates.
This function has identified numerous mistakes in ages provided in DOH
vital statistics.

### `calc_age` is better than subtracting the years

``` r
birth_date <- as.Date("1990-08-02")
current_date <- as.Date("2024-08-01")
simple_age <- year(current_date) - year(birth_date)
proper_age <- calc_age(from = birth_date, to = current_date)

head(data.table(birth_date, current_date, simple_age, proper_age))
```

| birth_date | current_date | simple_age | proper_age |
|:-----------|:-------------|-----------:|-----------:|
| 1990-08-02 | 2024-08-01   |         34 |         33 |

### `calc_age` is better than days / 365.25

``` r
dates <- data.table(
  birth = seq.Date(as.Date('2000-02-25'), as.Date('2000-03-02'), 1), 
  death = seq.Date(as.Date('2024-03-02'), as.Date('2024-02-25'), -1))
dates[, simple_age := round(as.integer(death - birth)/365.25)]
dates[, proper_age := calc_age(birth, death)]

head(dates)
```

| birth      | death      | simple_age | proper_age |
|:-----------|:-----------|-----------:|-----------:|
| 2000-02-25 | 2024-03-02 |         24 |         24 |
| 2000-02-26 | 2024-03-01 |         24 |         24 |
| 2000-02-27 | 2024-02-29 |         24 |         24 |
| 2000-02-28 | 2024-02-28 |         24 |         24 |
| 2000-02-29 | 2024-02-27 |         24 |         23 |
| 2000-03-01 | 2024-02-26 |         24 |         23 |

## convert_to_date()

`convert_to_date()` attempts to convert various US style date formats to
R Dates.

``` r
dates <- data.table(orig = c("2024-07-25", "07/26/2024", 
                             "07-27-2024", "20240728", 
                             "29 July, 2024", "July 30, 2024"))
dates[, rads_dates := convert_to_date(orig)]
dates[, simple_dates := as.Date(orig)]

head(dates)
```

| orig          | rads_dates | simple_dates |
|:--------------|:-----------|:-------------|
| 2024-07-25    | 2024-07-25 | 2024-07-25   |
| 07/26/2024    | 2024-07-26 | NA           |
| 07-27-2024    | 2024-07-27 | NA           |
| 20240728      | 2024-07-28 | NA           |
| 29 July, 2024 | 2024-07-29 | NA           |
| July 30, 2024 | 2024-07-30 | NA           |

This function is particularly useful when dealing with inconsistent date
formats within a single vector or column of your data.

## create_dictionary()

The `create_dictionary()` function generates a comprehensive data
dictionary for a given data.table or data.frame. It provides details
about variable types, sample values, and can incorporate descriptions
and notes from a reference table. The function can be used to both
understand a new dataset and document the products of your ETL
processes.

### Basic usage

Let’s create a sample dataset and generate a dictionary:

``` r
dt <- data.table(
  name = c("Alicia", "Bianca", "Clarence", "Dwane", "Eve"),
  gender = factor(c("F", "M", "M", "M", "F")),
  age = c(25, 30, 35, 40, 45),
  score = c(85.5, 92.0, 78.5, 88.0, 95.5)
)

dict <- create_dictionary(ph.data = dt, source = "sample_data")

head(dict, 10)
```

| source      | varname | vartype   | values   | factor_labels | desc | notes | dict_updated |
|:------------|:--------|:----------|:---------|:--------------|:-----|:------|:-------------|
| sample_data | name    | character | Alicia   | NA            | NA   | NA    | 2026-09-04   |
| sample_data | name    | character | Bianca   | NA            | NA   | NA    | 2026-09-04   |
| sample_data | name    | character | Clarence | NA            | NA   | NA    | 2026-09-04   |
| sample_data | name    | character | Dwane    | NA            | NA   | NA    | 2026-09-04   |
| sample_data | name    | character | Eve      | NA            | NA   | NA    | 2026-09-04   |
| sample_data | gender  | factor    | 1        | F             | NA   | NA    | 2026-09-04   |
| sample_data | gender  | factor    | 2        | M             | NA   | NA    | 2026-09-04   |
| sample_data | age     | integer   | 25       | NA            | NA   | NA    | 2026-09-04   |
| sample_data | age     | integer   | 30       | NA            | NA   | NA    | 2026-09-04   |
| sample_data | age     | integer   | 35       | NA            | NA   | NA    | 2026-09-04   |

### Suppressing sensitive information

You can suppress sample values for sensitive columns:

``` r
dict_suppressed <- create_dictionary(ph.data = dt, 
                                     source = "sample_data", 
                                     suppress = c("name"))

head(dict_suppressed, 10)
```

| source | varname | vartype | values | factor_labels | desc | notes | dict_updated |
|:---|:---|:---|:---|:---|:---|:---|:---|
| sample_data | name | character | *suppressed* | NA | NA | NA | 2026-09-04 |
| sample_data | gender | factor | 1 | F | NA | NA | 2026-09-04 |
| sample_data | gender | factor | 2 | M | NA | NA | 2026-09-04 |
| sample_data | age | integer | 25 | NA | NA | NA | 2026-09-04 |
| sample_data | age | integer | 30 | NA | NA | NA | 2026-09-04 |
| sample_data | age | integer | 35 | NA | NA | NA | 2026-09-04 |
| sample_data | age | integer | 40 | NA | NA | NA | 2026-09-04 |
| sample_data | age | integer | 45 | NA | NA | NA | 2026-09-04 |
| sample_data | score | numeric | 78.5 | NA | NA | NA | 2026-09-04 |
| sample_data | score | numeric | 85.5 | NA | NA | NA | 2026-09-04 |

### Incorporating reference information

You can include additional descriptions and notes using a reference
table:

``` r
ref_table <- data.table(
  source = rep("sample_data", 4),
  varname = c("name", "age", "gender", "score"),
  desc = c("Full name", "Age in years", "Gender", "Test score"),
  notes = c("May contain special characters", 
            "Rounded to nearest year", "Binary classification", 
            "Range: 0-100")
)

dict_with_ref <- create_dictionary(ph.data = dt, 
                                   source = "sample_data", 
                                   ph.ref = ref_table)

head(dict_with_ref, 8)
```

| source | varname | vartype | values | factor_labels | desc | notes | dict_updated |
|:---|:---|:---|:---|:---|:---|:---|:---|
| sample_data | name | character | Alicia | NA | Full name | May contain special characters | 2026-09-04 |
| sample_data | name | character | Bianca | NA | Full name | May contain special characters | 2026-09-04 |
| sample_data | name | character | Clarence | NA | Full name | May contain special characters | 2026-09-04 |
| sample_data | name | character | Dwane | NA | Full name | May contain special characters | 2026-09-04 |
| sample_data | name | character | Eve | NA | Full name | May contain special characters | 2026-09-04 |
| sample_data | gender | factor | 1 | F | Gender | Binary classification | 2026-09-04 |
| sample_data | gender | factor | 2 | M | Gender | Binary classification | 2026-09-04 |
| sample_data | age | integer | 25 | NA | Age in years | Rounded to nearest year | 2026-09-04 |

### Handling numerous unique values

For datasets with many unique values, create_dictionary() provides
summaries:

``` r
set.seed(98104)
large_dt <- data.table(
  id = 1:1000,
  category = sample(letters[1:10], 1000, replace = TRUE),
  value = round2(rnorm(1000), 2)
)

large_dict <- create_dictionary(ph.data = large_dt, 
                                source = "large_sample")

head(large_dict, 8)
```

| source | varname | vartype | values | factor_labels | desc | notes | dict_updated |
|:---|:---|:---|:---|:---|:---|:---|:---|
| large_sample | id | integer | min = 1, max = 1000 | NA | NA | NA | 2026-09-04 |
| large_sample | category | character | a | NA | NA | NA | 2026-09-04 |
| large_sample | category | character | b | NA | NA | NA | 2026-09-04 |
| large_sample | category | character | c | NA | NA | NA | 2026-09-04 |
| large_sample | category | character | d | NA | NA | NA | 2026-09-04 |
| large_sample | category | character | e | NA | NA | NA | 2026-09-04 |
| large_sample | category | character | … | NA | NA | NA | 2026-09-04 |
| large_sample | value | numeric | min = -3.33, max = 3.73 | NA | NA | NA | 2026-09-04 |

## data_modeler()

`data_modeler()` receives a data.table object and returns a data.table
of similar structure and content, but with uncorrelated data across
columns. For example, a column of dates will become a column of dates of
a similar range, and distribution, but randomly distributed across
observations. Common use cases include:

- demonstrating a statistic or visualization without exposing the
  audience to “real” data or results
- sharing code that generates a data set for minimally viable examples
  used in requesting help from, or teaching, others
- creating data sets programmatically for (unit) testing or training

There are two kinds of output that `data_modeler()` returns, either the
data table itself, or a list object of strings that can be evaluated to
create the data table. In addition, `data_modeler()` can
output-to-terminal a human readable version of the generation code that
the user can copy and paste into their own scripts for sharing publicly.

`data_modeler()` makes some guesses as to if a column’s content should
be randomized (such as person names or blood pressures) or kept but
randomly distributed (such as levels of response to a question or city
names). This is intended to generate random data or to retain original
categories where appropriate. It bases these guesses on the data type
(integer or string), and complexity (e.g. 75% being unique data), but
not the meaning of the data (i.e. it doesn’t know that a number is a
“zip code” and doesn’t know that a string is a “human name”). Variables
that are identified as non-categorical will, in most cases, be replaced
with a uniform distribution of noisy, but similarly shaped, data
(e.g. floating point numbers of the same range and precision, but in a
random uniform distribution, or a “lorem ipsum” string of similar
lengths). Variables identified as categorical will, in most cases, be
replaced with identical categories in a similar distribution to the
original, but randomly assigned across observations (a data set of 95%
males and 5% females would still generate a data set of roughly 95%
males and 5% females).

Two parameters are available to adjust the assumptions data_modeler uses
to identify categorical values. These are “categorical_threshold” and
“proportional_threshold”.

- “categorical_threshold”: defines how many unique categories can exist
  in the variable before data_modeler assumes the variable isn’t
  categorical. Above this number, the value will not be considered
  categorical. This currently defaults to 61.
- “proportional_threshold”: defines the proportion of values that can be
  unique before data_modeler() assumes the variable isn’t categorical.
  This currently defaults to 0.75.

### data privacy caveats

#### uncorrelated may not always equal non-informative

`data_modeler()` creates an uncorrelated column of data to substitute
the original by randomly reassigning values across that column. However,
this does not ensure that meaningful information is not passed along.
Note that, in most cases, categorical observations are distributed in
proportion to the source data. So, if the provided data set is of
categorical outcomes in a single population, the uncorrelated result
would still show a similar rate of that outcome in that population
because all observations would be for the same population group. The
analyst should consider if this is acceptable or not and take measures
to correct if necessary by either changing the input data or modifying
the synthetic data. A simple approach in the above example would be to
add one or more additional population groups so that the outcomes would
be distributed, removing the ability to estimate the rate for the
smaller population (in an uncorrelated result, the rate of the
categorical outcome would tend to be similar in all populations.)

### walkthrough

For the examples below, we create a “real” data set and show how to use
`data_modeler()` and how the synthetic and “real” data differ.

Our demo “real” data has one indicator variable that represents an
outcome that is never in the White population, sometimes in the Asian
population, and always in other Races. In an uncorrelated (and so
non-informative) synthetic data set, we would expect this indicator to
no longer be biased by race.

``` r
DT.real.data <- data.table(
   id = 1:1000,
   geo_county = sample(c("County1", "County2"), 100, replace = TRUE, prob = c(0.494, 0.506)),
   race = factor(sample(c("Asian", "AIAN", "Black", "Hispanic", "NHPI", "White", "Other", "Multiple", NA), 1000, replace = T, prob = c(.19,.01,.07,.11,.01,.35,.07,.14,.02)), levels = c("Asian", "AIAN", "Black", "Hispanic", "NHPI", "White", "Other", "Multiple", NA)),
   sex = as.factor(sample(c("Male","Female"), 1000, replace = T)),
   geo_region = factor(sample(c("North", "South", "East", "West"), 100, replace = TRUE, prob = c(0.241, 0.229, 0.258, 0.272)), levels = c("North", "South", "East", "West"), ordered = FALSE))

# Attach a biased indicator.
#indicator1, all White population are "never", all Asians population, "sometimes", and everyone else, "always"
   DT.real.data[, indicator1 := ifelse(race == "White", "never",
                         ifelse(race == "Asian", "sometimes",
                                "always"))]
```

``` r
##Observe that modeled data have the same structure as the original
DT.synthetic.data <- data_modeler(ph.data = DT.real.data, #our "real" data
                                number_of_observations =  100, #number of observations to create in the synthetic data
                                comments = TRUE, #whether or not to include comments in code (only matters for return_code == TRUE or print_code == TRUE)
                                return_code = FALSE, #return a list object of strings for creating the synthetic data instead of the data itself. leave FALSE to receive synthetic data
                              print_code = FALSE) #print the generation code to terminal. useful for both review and if you wish to copy into other contexts, such as a shareable script or in a chat with a LLM/AI
```

You can observe that the data structures are the same for both data
frames:

```` markdown
```{r}
identical(str(DT.real.data), str(DT.synthetic.data))
```
````

    Classes 'data.table' and 'data.frame':  1000 obs. of  6 variables:
     $ id        : int  1 2 3 4 5 6 7 8 9 10 ...
     $ geo_county: chr  "County2" "County2" "County1" "County1" ...
     $ race      : Factor w/ 8 levels "Asian","AIAN",..: 4 8 1 6 1 6 4 8 8 1 ...
     $ sex       : Factor w/ 2 levels "Female","Male": 2 1 1 1 1 2 1 1 1 1 ...
     $ geo_region: Factor w/ 4 levels "North","South",..: 4 3 1 3 4 3 1 3 4 1 ...
     $ indicator1: chr  "always" "always" "sometimes" "never" ...
     - attr(*, ".internal.selfref")=<pointer: 0x0000011160128e90> 
    Classes 'data.table' and 'data.frame':  100 obs. of  6 variables:
     $ id        : int  1 2 3 4 5 6 7 8 9 10 ...
     $ geo_county: chr  "County1" "County1" "County2" "County1" ...
     $ race      : Factor w/ 8 levels "Asian","AIAN",..: 8 3 1 6 1 4 6 7 7 6 ...
     $ sex       : Factor w/ 2 levels "Female","Male": 1 1 2 2 1 1 2 1 2 2 ...
     $ geo_region: Factor w/ 4 levels "North","South",..: 1 2 3 4 4 4 3 1 4 3 ...
     $ indicator1: chr  "never" "never" "always" "always" ...
     - attr(*, ".internal.selfref")=<pointer: 0x0000011160128e90> 
    [1] TRUE

But we can see that the original bias of Whites in the never group,
Asians in the sometimes group, and all others in the always group now no
longer holds.

``` r
prop.table(table(DT.real.data[,.(indicator1,race)]))
```

               race
    indicator1       Asian       AIAN      Black   Hispanic       NHPI      White
      always    0.00000000 0.01940756 0.05617978 0.12768131 0.01225741 0.00000000
      never     0.00000000 0.00000000 0.00000000 0.00000000 0.00000000 0.37078652
      sometimes 0.18998979 0.00000000 0.00000000 0.00000000 0.00000000 0.00000000
               race
    indicator1       Other   Multiple
      always    0.06639428 0.15730337
      never     0.00000000 0.00000000
      sometimes 0.00000000 0.00000000

``` r
prop.table(table(DT.synthetic.data[,.(indicator1,race)]))
```

               race
    indicator1       Asian       AIAN      Black   Hispanic       NHPI      White
      always    0.07291667 0.01041667 0.01041667 0.02083333 0.00000000 0.16666667
      never     0.05208333 0.00000000 0.04166667 0.01041667 0.00000000 0.09375000
      sometimes 0.04166667 0.00000000 0.05208333 0.05208333 0.00000000 0.10416667
               race
    indicator1       Other   Multiple
      always    0.04166667 0.03125000
      never     0.03125000 0.07291667
      sometimes 0.03125000 0.06250000

Notice that you may see extreme, apparently biased, results in the
outcomes. This is still randomly distributed and you can observe these
change if you recreate the synthetic.

You can review, share, and execute the code used to create the synthetic
data in two ways. Manually by printing it to terminal and copying it
into your R script, or by receiving and processing the text object. The
first is more useful for review and sharing with others, the latter is
more useful for programmatic handling of the instruction set.

``` r
DT.synthetic.data <- data_modeler(ph.data = DT.real.data,
                                  number_of_observations =  100, 
                                  comments = TRUE, 
                                  return_code = FALSE,
                                  print_code = TRUE) # TRUE allows you to copy code from your terminal output
```

    DT <- data.table::data.table( 
    `id` = as.integer(1:100), # as an identifying (all unique) integer 
    `geo_county` = sample(c("County2", "County1"), 100, replace = TRUE, prob = c(0.5, 0.5)), # as categorical character (non factor) 
    `race` = factor(sample(c("Asian", "AIAN", "Black", "Hispanic", "NHPI", "White", "Other", "Multiple", NA), 100, replace = TRUE, prob = c(0.186, 0.019, 0.055, 0.125, 0.012, 0.363, 0.065, 0.154, 0.021)), levels = c("Asian", "AIAN", "Black", "Hispanic", "NHPI", "White", "Other", "Multiple", NA), ordered = FALSE), # as factor 
    `sex` = factor(sample(c("Female", "Male"), 100, replace = TRUE, prob = c(0.523, 0.477)), levels = c("Female", "Male"), ordered = FALSE), # as factor 
    `geo_region` = factor(sample(c("North", "South", "East", "West"), 100, replace = TRUE, prob = c(0.22, 0.21, 0.29, 0.28)), levels = c("North", "South", "East", "West"), ordered = FALSE), # as factor 
    `indicator1` = sample(c("always", "sometimes", "never", NA), 100, replace = TRUE, prob = c(0.43, 0.363, 0.186, 0.021))) # as categorical character (non factor)

The code below is what is used to generate the synthetic data. Using
this approach you can see the data, sample approach and rates for each
variable. Because we ran `data_modeler()` with `comments = TRUE`, we
also see a human-readable string at the end of each line describing how
each variable was classified by data_modeler. This allows you to review
the logic, make changes, and share the code with others.

Note, the above approach requires the user to copy and paste output from
their terminal. If you wish to check, modify, and extract the code
without human intervention, you need to receive the text as a list
object using `return_code = TRUE`:

``` r
DT.synthetic.data.instructions <- data_modeler(ph.data = DT.real.data,
                                number_of_observations =  100, 
                                comments = FALSE, 
                                return_code = TRUE, #TRUE will cause data_modeler() to return a list object of the text instead of a DT of synthetic data
                                print_code = FALSE)

head(DT.synthetic.data.instructions)
```

    [[1]]
    [1] "DT <- data.table::data.table("

    [[2]]
    [1] "`id` = as.integer(1:100),"

    [[3]]
    [1] "`geo_county` = sample(c(\"County2\", \"County1\"), 100, replace = TRUE, prob = c(0.5, 0.5)),"

    [[4]]
    [1] "`race` = factor(sample(c(\"Asian\", \"AIAN\", \"Black\", \"Hispanic\", \"NHPI\", \"White\", \"Other\", \"Multiple\", NA), 100, replace = TRUE, prob = c(0.186, 0.019, 0.055, 0.125, 0.012, 0.363, 0.065, 0.154, 0.021)), levels = c(\"Asian\", \"AIAN\", \"Black\", \"Hispanic\", \"NHPI\", \"White\", \"Other\", \"Multiple\", NA), ordered = FALSE),"

    [[5]]
    [1] "`sex` = factor(sample(c(\"Female\", \"Male\"), 100, replace = TRUE, prob = c(0.523, 0.477)), levels = c(\"Female\", \"Male\"), ordered = FALSE),"

    [[6]]
    [1] "`geo_region` = factor(sample(c(\"North\", \"South\", \"East\", \"West\"), 100, replace = TRUE, prob = c(0.22, 0.21, 0.29, 0.28)), levels = c(\"North\", \"South\", \"East\", \"West\"), ordered = FALSE),"

After processing the text as desired, you can execute it, creating the
desired synthetic data object, as follows:

``` r
## Manually convert received code into data
codeText <- paste(unlist(DT.synthetic.data.instructions), collapse =" \n" )
DT.synthetic.data.manual <- eval( parse(text = paste0(codeText)))
```

Now you can visually confirm that the class structure of each of the
tables is the same:

``` r
str(DT.real.data)
```

    Classes 'data.table' and 'data.frame':  1000 obs. of  6 variables:
     $ id        : int  1 2 3 4 5 6 7 8 9 10 ...
     $ geo_county: chr  "County2" "County2" "County1" "County1" ...
     $ race      : Factor w/ 8 levels "Asian","AIAN",..: 4 8 1 6 1 6 4 8 8 1 ...
     $ sex       : Factor w/ 2 levels "Female","Male": 2 1 1 1 1 2 1 1 1 1 ...
     $ geo_region: Factor w/ 4 levels "North","South",..: 4 3 1 3 4 3 1 3 4 1 ...
     $ indicator1: chr  "always" "always" "sometimes" "never" ...
     - attr(*, ".internal.selfref")=<pointer: 0x0000011160128e90> 

``` r
str(DT.synthetic.data)
```

    Classes 'data.table' and 'data.frame':  100 obs. of  6 variables:
     $ id        : int  1 2 3 4 5 6 7 8 9 10 ...
     $ geo_county: chr  "County1" "County2" "County2" "County1" ...
     $ race      : Factor w/ 8 levels "Asian","AIAN",..: 3 6 4 1 6 NA 3 6 3 3 ...
     $ sex       : Factor w/ 2 levels "Female","Male": 2 2 1 2 1 1 2 1 2 1 ...
     $ geo_region: Factor w/ 4 levels "North","South",..: 3 4 3 4 4 2 1 4 4 4 ...
     $ indicator1: chr  "sometimes" "sometimes" "sometimes" "always" ...
     - attr(*, ".internal.selfref")=<pointer: 0x0000011160128e90> 

``` r
str(DT.synthetic.data.manual)
```

    Classes 'data.table' and 'data.frame':  100 obs. of  6 variables:
     $ id        : int  1 2 3 4 5 6 7 8 9 10 ...
     $ geo_county: chr  "County1" "County2" "County2" "County2" ...
     $ race      : Factor w/ 8 levels "Asian","AIAN",..: 6 2 6 6 3 6 1 8 8 6 ...
     $ sex       : Factor w/ 2 levels "Female","Male": 1 1 2 1 1 2 2 2 2 1 ...
     $ geo_region: Factor w/ 4 levels "North","South",..: 4 3 3 3 3 4 1 2 2 1 ...
     $ indicator1: chr  "sometimes" "sometimes" "sometimes" "always" ...
     - attr(*, ".internal.selfref")=<pointer: 0x0000011160128e90> 

``` r
sapply(DT.real.data, class)
```

             id  geo_county        race         sex  geo_region  indicator1 
      "integer" "character"    "factor"    "factor"    "factor" "character" 

``` r
sapply(DT.synthetic.data, class)
```

             id  geo_county        race         sex  geo_region  indicator1 
      "integer" "character"    "factor"    "factor"    "factor" "character" 

``` r
sapply(DT.synthetic.data.manual, class)
```

             id  geo_county        race         sex  geo_region  indicator1 
      "integer" "character"    "factor"    "factor"    "factor" "character" 

Finally, each time data_modeler is executed, there is a randomness to
how the data are created. If you wish to create identical data sets, be
sure to set seed before executing:

``` r
DT.synthetic.data.random <- data_modeler(ph.data = DT.real.data,
                                number_of_observations =  100, 
                                comments = TRUE, 
                                return_code = FALSE,
                                print_code = FALSE) 

set.seed(1000)
DT.synthetic.data.s1000a <- data_modeler(ph.data = DT.real.data,
                                number_of_observations =  100, 
                                comments = TRUE, 
                                return_code = FALSE,
                                print_code = FALSE) 

set.seed(1000)
DT.synthetic.data.s1000b <- data_modeler(ph.data = DT.real.data,
                                number_of_observations =  100, 
                                comments = TRUE, 
                                return_code = FALSE,
                                print_code = FALSE) 
```

Comparing a table with a random seed to one with a fixed seed, we expect
the resulting tables to differ:

``` r
identical(DT.synthetic.data.random, DT.synthetic.data.s1000a)
```

    [1] FALSE

When using the same seed for distinct rounds, we would expect the
resulting tables to be identical:

``` r
identical(DT.synthetic.data.s1000a, DT.synthetic.data.s1000b)
```

    [1] TRUE

## format_time() and format_time_simple()

These functions format numeric values (including dates) into
human-readable time chunks. They are often used for summarizing years
and can be used for identifying unexpected gaps.

``` r
years <- c(2001:2003, 
           2005, 
           2008, 
           2011:2012)

dates <- as.Date(c("2024-01-01", "2024-01-02", "2024-01-03",
                   "2024-01-06", 
                   "2024-01-09", "2024-01-10", "2024-01-11", "2024-01-12"))

dt <- data.table(desc = c('format_time', 'format_time_simple', '',
                          'format_time', 'format_time_simple'), 
                 data = c(format_time(years), format_time_simple(years), '', 
                          format_time(dates), format_time_simple(dates)))
head(dt)
```

| desc | data |
|:---|:---|
| format_time | 2001-2003, 2005, 2008, 2011-2012 |
| format_time_simple | 2001-2012 |
|  |  |
| format_time | 2024-01-01 to 2024-01-03, 2024-01-06, 2024-01-09 to 2024-01-12 |
| format_time_simple | 2024-01-01 to 2024-01-12 |

## multi_t_test()

The `multi_t_test()` function performs t-tests comparing multiple groups
against a reference group using means, standard errors, and the sample
size (when available).

### Basic usage

Let’s create a sample dataset and use `multi_t_test()` to compare
birthweights across different maternal age groups:

``` r
# Sample data
age_groups <- c("18-24", "25-29", "30-34", "35-39", "40+")
birthweight_means <- c(3150, 3450, 3400, 3250, 3100)  # in grams
birthweight_ses <- c(50, 45, 40, 55, 60)
sample_sizes <- c(500, 800, 750, 400, 200)
reference_group <- 3  # comparing all groups to the 30-34 age group

# Perform multi_t_test
birthweight_comparison <- multi_t_test(means = birthweight_means,
                                       ses = birthweight_ses,
                                       reference_index = reference_group,
                                       n = sample_sizes,
                                       alternative = 'two.sided',
                                       df_method = "estimated", 
                                       alpha = 0.05)

# Add age group labels to the results
birthweight_comparison[, Age_Group := age_groups]

head(birthweight_comparison)
```

| comparison | diff_means | ci_lower | ci_upper | p.value | significant | t.statistic | df | df_method | Age_Group |
|:---|---:|---:|---:|---:|:---|---:|---:|:---|:---|
| Group 1 vs Reference | -250 | -375.64316 | -124.3568 | 0.0001005 | TRUE | -3.9043440 | 1054.3852 | estimated | 18-24 |
| Group 2 vs Reference | 50 | -68.09846 | 168.0985 | 0.4064107 | FALSE | 0.8304548 | 1536.8996 | estimated | 25-29 |
| Group 3 (Reference) | 0 | NA | NA | NA | NA | NA | NA | estimated | 30-34 |
| Group 4 vs Reference | -150 | -283.49100 | -16.5090 | 0.0276885 | TRUE | -2.2056439 | 811.7334 | estimated | 35-39 |
| Group 5 vs Reference | -300 | -441.76996 | -158.2300 | 0.0000390 | TRUE | -4.1602515 | 394.4939 | estimated | 40+ |

### Key features

1.  **Flexible degrees of freedom calculation**: The function offers
    four methods for calculating degrees of freedom:

    - “**estimated**” (default): Uses the Welch–Satterthwaite equation
    - “**conservative**”: Uses the minimum possible degrees of freedom
      (df = 2); lower Type I Error (false +) and higher Type II Error
      (false -)
    - “**moderate**”: Uses the number of groups minus 1 (df = k - 1)
    - “**liberal**”: Assumes infinite degrees of freedom (df = Inf);
      higher Type I Error (false +) and lower Type II Error (false -)

2.  **Sample size estimation**: If sample sizes are not provided, the
    function can estimate them based on the distribution of mean values.

3.  **Adjustment for multiple comparisons (optional)**: If desired, it
    will adjust p-values for multiple comparisons using one of two
    methods (Holm-Bonferroni or Benjamini-Hochberg).

4.  **Comprehensive output**: The function returns a data.table
    containing comparison results, including difference in means,
    confidence intervals, p-values, and significance indicators.

## round2()

`round2()` rounds numbers the way we learned in elementary school: if
the digit to the right of the rounding position is 5 or greater, round
up; otherwise, round down. ***Note!*** *Base R’s `round` function
follows a different logic (IEC 60559 / IEEE 754 standards), which
specifies rounding to the nearest even number.*

``` r
set.seed(98104)
dt <- data.table(orig = seq(0.5, 5.5, 1))
dt[, round2 := round2(orig)]
dt[, baseR := round(orig)]
dt[round2 != baseR, different := '*']
head(dt)
```

| orig | round2 | baseR | different |
|-----:|-------:|------:|:----------|
|  0.5 |      1 |     0 | \*        |
|  1.5 |      2 |     2 | NA        |
|  2.5 |      3 |     2 | \*        |
|  3.5 |      4 |     4 | NA        |
|  4.5 |      5 |     4 | \*        |
|  5.5 |      6 |     6 | NA        |

Like the base R `round` function, `round2` can also be used to round
large numbers to convey uncertainty in estimates

``` r
# round to hundreds
round2(123456, -2)
```

    [1] 123500

``` r
# round to thousands
round2(123456, -3)
```

    [1] 123000

## string_clean()

`string_clean()` cleans string and factor columns in a data.frame or
data.table. It eliminates random white spaces and pseudo-white spaces
and sets blanks to true NA.

``` r
# create table 
dt <- data.table(
  name = c(" John   ", "Jane  Doe", "Bob Smith", "  ", "  Edward  Jenner"),
  category = c("A ", "   B", "", "D", "E      ")
)
print(dt$category)
```

    [1] "A "      "   B"    ""        "D"       "E      "

``` r
head(dt)
```

| name          | category |
|:--------------|:---------|
| John          | A        |
| Jane Doe      | B        |
| Bob Smith     |          |
|               | D        |
| Edward Jenner | E        |

``` r
# clean table
string_clean(dt)
print(dt$category)
```

    [1] "A" "B" NA  "D" "E"

``` r
head(dt)
```

| name          | category |
|:--------------|:---------|
| John          | A        |
| Jane Doe      | B        |
| Bob Smith     | NA       |
| NA            | D        |
| Edward Jenner | E        |

## std_error()

`std_error()` calculates the standard error of the mean for a vector,
columns in a table, or a list. R does not have a built-in standard error
of the mean function, so we created one for `rads`.

### Use with a vector

``` r
set.seed(98104)
x <- rnorm(1000)
se <- std_error(x)
print(paste("Standard Error:", round2(se, 5)))
```

    [1] "Standard Error: 0.03207"

### Use with a data.table / data.frame

``` r
set.seed(98104)
dt <- data.table(x = rnorm(1000), y = rnorm(1000))
se <- std_error(dt)
se <- round2(se, 5)
print(se)
```

          x       y 
    0.03207 0.03235 

### Use with a list

``` r
set.seed(98104)
mylist <- list(x = rnorm(1000), y = rnorm(1000))
se <- std_error(mylist) # returns a list with the standard errors
se <- lapply(se, round2, n = 5)
print(se)
```

    $x
    [1] 0.03207

    $y
    [1] 0.03235

## substrRight()

`substrRight()` extracts a substring from the right side of a string. It
complements the base R function `substr`.

``` r
text <- "Hello, World!"
substr_right <- substrRight(text, 2, 6)
print(substr_right)
```

    [1] "World"

This function is useful when you need to extract the right hand portions
of strings, e.g., the last 4 digits of a phone number.

# Conclusion

These utility functions provide tools for common data manipulation and
analysis tasks. By leveraging these functions, you can streamline your
workflow, improve code readability, and handle various data-related
challenges more efficiently.

Remember to consult the individual function documentation for more
detailed information on usage and parameters. Happy coding!

– *Updated September 04, 2026 (rads v2.0.0)*
