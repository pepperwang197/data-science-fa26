Antibiotics
================
Pepper Wang
2026-10-07

*Purpose*: Creating effective data visualizations is an *iterative*
process; very rarely will the first graph you make be the most
effective. The most effective thing you can do to be successful in this
iterative process is to *try multiple graphs* of the same data.

Furthermore, judging the effectiveness of a visual is completely
dependent on *the question you are trying to answer*. A visual that is
totally ineffective for one question may be perfect for answering a
different question.

In this challenge, you will practice *iterating* on data visualization,
and will anchor the *assessment* of your visuals using two different
questions.

*Note*: Please complete your initial visual design **alone**. Work on
both of your graphs alone, and save a version to your repo *before*
coming together with your team. This way you can all bring a diversity
of ideas to the table!

<!-- include-rubric -->

# Grading Rubric

<!-- -------------------------------------------------- -->

Unlike exercises, **challenges will be graded**. The following rubrics
define how you will be graded, both on an individual and team basis.

## Individual

<!-- ------------------------- -->

| Category | Needs Improvement | Satisfactory |
|----|----|----|
| Effort | Some task **q**’s left unattempted | All task **q**’s attempted |
| Observed | Did not document observations, or observations incorrect | Documented correct observations based on analysis |
| Supported | Some observations not clearly supported by analysis | All observations clearly supported by analysis (table, graph, etc.) |
| Assessed | Observations include claims not supported by the data, or reflect a level of certainty not warranted by the data | Observations are appropriately qualified by the quality & relevance of the data and (in)conclusiveness of the support |
| Specified | Uses the phrase “more data are necessary” without clarification | Any statement that “more data are necessary” specifies which *specific* data are needed to answer what *specific* question |
| Code Styled | Violations of the [style guide](https://style.tidyverse.org/) hinder readability | Code sufficiently close to the [style guide](https://style.tidyverse.org/) |

## Submission

<!-- ------------------------- -->

Make sure to commit both the challenge report (`report.md` file) and
supporting files (`report_files/` folder) when you are done! Then submit
a link to Canvas. **Your Challenge submission is not complete without
all files uploaded to GitHub.**

``` r
library(tidyverse)
```

    ## ── Attaching core tidyverse packages ──────────────────────── tidyverse 2.0.0 ──
    ## ✔ dplyr     1.2.1     ✔ readr     2.2.0
    ## ✔ forcats   1.0.1     ✔ stringr   1.6.0
    ## ✔ ggplot2   4.0.3     ✔ tibble    3.3.1
    ## ✔ lubridate 1.9.5     ✔ tidyr     1.3.2
    ## ✔ purrr     1.2.2     
    ## ── Conflicts ────────────────────────────────────────── tidyverse_conflicts() ──
    ## ✖ dplyr::filter() masks stats::filter()
    ## ✖ dplyr::lag()    masks stats::lag()
    ## ℹ Use the conflicted package (<http://conflicted.r-lib.org/>) to force all conflicts to become errors

``` r
library(ggrepel)
```

*Background*: The data\[1\] we study in this challenge report the
[*minimum inhibitory
concentration*](https://en.wikipedia.org/wiki/Minimum_inhibitory_concentration)
(MIC) of three drugs for different bacteria. The smaller the MIC for a
given drug and bacteria pair, the more practical the drug is for
treating that particular bacteria. An MIC value of *at most* 0.1 is
considered necessary for treating human patients.

These data report MIC values for three antibiotics—penicillin,
streptomycin, and neomycin—on 16 bacteria. Bacteria are categorized into
a genus based on a number of features, including their resistance to
antibiotics.

``` r
## NOTE: If you extracted all challenges to the same location,
## you shouldn't have to change this filename
filename <- "./data/antibiotics.csv"

## Load the data
df_antibiotics <- read_csv(filename)
```

    ## Rows: 16 Columns: 5
    ## ── Column specification ────────────────────────────────────────────────────────
    ## Delimiter: ","
    ## chr (2): bacteria, gram
    ## dbl (3): penicillin, streptomycin, neomycin
    ## 
    ## ℹ Use `spec()` to retrieve the full column specification for this data.
    ## ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.

``` r
df_antibiotics %>% knitr::kable()
```

| bacteria                        | penicillin | streptomycin | neomycin | gram     |
|:--------------------------------|-----------:|-------------:|---------:|:---------|
| Aerobacter aerogenes            |    870.000 |         1.00 |    1.600 | negative |
| Brucella abortus                |      1.000 |         2.00 |    0.020 | negative |
| Bacillus anthracis              |      0.001 |         0.01 |    0.007 | positive |
| Diplococcus pneumonia           |      0.005 |        11.00 |   10.000 | positive |
| Escherichia coli                |    100.000 |         0.40 |    0.100 | negative |
| Klebsiella pneumoniae           |    850.000 |         1.20 |    1.000 | negative |
| Mycobacterium tuberculosis      |    800.000 |         5.00 |    2.000 | negative |
| Proteus vulgaris                |      3.000 |         0.10 |    0.100 | negative |
| Pseudomonas aeruginosa          |    850.000 |         2.00 |    0.400 | negative |
| Salmonella (Eberthella) typhosa |      1.000 |         0.40 |    0.008 | negative |
| Salmonella schottmuelleri       |     10.000 |         0.80 |    0.090 | negative |
| Staphylococcus albus            |      0.007 |         0.10 |    0.001 | positive |
| Staphylococcus aureus           |      0.030 |         0.03 |    0.001 | positive |
| Streptococcus fecalis           |      1.000 |         1.00 |    0.100 | positive |
| Streptococcus hemolyticus       |      0.001 |        14.00 |   10.000 | positive |
| Streptococcus viridans          |      0.005 |        10.00 |   40.000 | positive |

# Visualization

<!-- -------------------------------------------------- -->

### **q1** Prototype 5 visuals

To start, construct **5 qualitatively different visualizations of the
data** `df_antibiotics`. These **cannot** be simple variations on the
same graph; for instance, if two of your visuals could be made identical
by calling `coord_flip()`, then these are *not* qualitatively different.

For all five of the visuals, you must show information on *all 16
bacteria*. For the first two visuals, you must *show all variables*.

*Hint 1*: Try working quickly on this part; come up with a bunch of
ideas, and don’t fixate on any one idea for too long. You will have a
chance to refine later in this challenge.

*Hint 2*: The data `df_antibiotics` are in a *wide* format; it may be
helpful to `pivot_longer()` the data to make certain visuals easier to
construct.

#### Visual 1 (All variables)

In this visual you must show *all three* effectiveness values for *all
16 bacteria*. This means **it must be possible to identify each of the
16 bacteria by name.** You must also show whether or not each bacterium
is Gram positive or negative.

``` r
theme_common <- function() {
  theme_minimal() %+replace%
  theme(
    axis.text.x = element_text(size = 12),
    axis.text.y = element_text(size = 12),
    axis.title.x = element_text(margin = margin(4, 4, 4, 4), size = 16),
    axis.title.y = element_text(margin = margin(4, 4, 4, 4), size = 16, angle = 90),

    legend.title = element_text(size = 16),
    legend.text = element_text(size = 12),

    strip.text.x = element_text(size = 12),
    strip.text.y = element_text(size = 12),

    panel.grid.major = element_line(color = "grey90"),
    panel.grid.minor = element_line(color = "grey90"),

    aspect.ratio = 4 / 4,

    plot.margin = unit(c(t = +0, b = +0, r = +0, l = +0), "cm"),
    plot.title = element_text(size = 18),
    plot.title.position = "plot",
    plot.subtitle = element_text(size = 16),
    plot.caption = element_text(size = 12),

    panel.border = element_rect(colour = "black", fill = NA, linewidth = 1)
  )
}
```

``` r
df_antibiotics |>
  pivot_longer(
    cols = c(penicillin, streptomycin, neomycin),
    names_to = "antibiotic",
    values_to = "mic"
  ) |>
  mutate(bacteria = fct_reorder(bacteria, mic)) |>
  ggplot(aes(antibiotic, bacteria, fill = mic)) +
  geom_tile() +
  scale_fill_viridis_c(transform = "log10") +
  facet_grid(gram ~ ., scales = "free_y") +
  labs(
    title = "MIC values for bacteria for neomycin, penicillin, and streptomycin"
  )
```

![](c05-antibiotics-assignment_files/figure-gfm/q1.1-1.png)<!-- -->

#### Visual 2 (All variables)

In this visual you must show *all three* effectiveness values for *all
16 bacteria*. This means **it must be possible to identify each of the
16 bacteria by name.** You must also show whether or not each bacterium
is Gram positive or negative.

Note that your visual must be *qualitatively different* from *all* of
your other visuals.

``` r
df_antibiotics |>
  pivot_longer(
    cols = c(penicillin, streptomycin, neomycin),
    names_to = "antibiotic",
    values_to = "mic"
  ) |>
  mutate(bacteria = fct_reorder(bacteria, mic)) |>
  ggplot(aes(
    x = mic,
    y = bacteria,
    color = antibiotic
  )) +
  geom_point(size = 3) +
  scale_x_log10() +
  geom_vline(xintercept = 0.1) +
  facet_grid(gram ~ ., scales = "free_y") +
  labs(
    title = "MIC values for bacteria for neomycin, penicillin, and streptomycin"
  )
```

![](c05-antibiotics-assignment_files/figure-gfm/q1.2-1.png)<!-- -->

``` r
df_antibiotics |>
  pivot_longer(
    cols = c(penicillin, streptomycin, neomycin),
    names_to = "antibiotic",
    values_to = "mic"
  ) |>
  mutate(bacteria = fct_reorder(bacteria, mic)) |>
  ggplot(aes(mic, bacteria, fill = antibiotic)) +
  geom_col(position = "dodge") +
  scale_x_log10() +
  geom_vline(xintercept = 0.1) +
  facet_grid(gram ~ ., scales = "free_y") +
  labs(
    title = "MIC values for bacteria for neomycin, penicillin, and streptomycin"
  )
```

![](c05-antibiotics-assignment_files/figure-gfm/unnamed-chunk-1-1.png)<!-- -->

(comment: I made this bar graph while doing revisions and it’s not
different enough from my existing Visual 2 (the scatterplot) to be its
own visual, but it’s useful enough that I want to keep it)

#### Visual 3 (Some variables)

In this visual you may show a *subset* of the variables (`penicillin`,
`streptomycin`, `neomycin`, `gram`), but you must still show *all 16
bacteria*.

Note that your visual must be *qualitatively different* from *all* of
your other visuals.

``` r
df_antibiotics |>
  pivot_longer(
    cols = c(penicillin, streptomycin, neomycin),
    names_to = "antibiotic",
    values_to = "mic"
  ) |>
  mutate(effective = mic <= 0.1) |>
  ggplot(aes(
    antibiotic,
    fill = effective
  )) +
  geom_bar(position = "dodge") +
  facet_grid(. ~ gram) +
  labs(
    title = "Number of bacteria each antibiotic is effective or ineffective against"
  )
```

![](c05-antibiotics-assignment_files/figure-gfm/unnamed-chunk-2-1.png)<!-- -->

#### Visual 4 (Some variables)

In this visual you may show a *subset* of the variables (`penicillin`,
`streptomycin`, `neomycin`, `gram`), but you must still show *all 16
bacteria*.

Note that your visual must be *qualitatively different* from *all* of
your other visuals.

``` r
df_antibiotics |>
  separate(
    col = bacteria,
    into = c("genus", "species"),
    sep = " "
  ) |>
  mutate(
    genus = if_else(
      !(genus %in% c(
        "Streptococcus", "Salmonella", "Staphylococcus", "Diplococcus"
      )),
      "other",
      genus
    )
  ) |>
  ggplot(aes(
    x = streptomycin,
    y = neomycin
  )) +
  geom_point(
    mapping = aes(color = genus),
    size = 5
  ) +
  theme_common() +
  scale_x_log10() +
  scale_y_log10() +
  geom_hline(yintercept = 0.1) +
  geom_vline(xintercept = 0.1) +
  labs(
    title = "MIC values for neomycin vs streptomycin"
  )
```

    ## Warning: Expected 2 pieces. Additional pieces discarded in 1 rows [10].

![](c05-antibiotics-assignment_files/figure-gfm/q1.4.1-1.png)<!-- -->

``` r
df_antibiotics |>
  separate(
    col = bacteria,
    into = c("genus", "species"),
    sep = " "
  ) |>
  mutate(
    genus = if_else(
      !(genus %in% c(
        "Streptococcus", "Salmonella", "Staphylococcus", "Diplococcus"
      )),
      "other",
      genus
    )
  ) |>
  ggplot(aes(
    x = streptomycin,
    y = penicillin
  )) +
  geom_point(
    mapping = aes(color = genus),
    size = 5
  ) +
  theme_common() +
  scale_x_log10() +
  scale_y_log10() +
  geom_hline(yintercept = 0.1) +
  geom_vline(xintercept = 0.1) +
  labs(
    title = "MIC values for penicillin vs streptomycin"
  )
```

    ## Warning: Expected 2 pieces. Additional pieces discarded in 1 rows [10].

![](c05-antibiotics-assignment_files/figure-gfm/q1.4.2-1.png)<!-- -->

``` r
df_antibiotics |>
  separate(
    col = bacteria,
    into = c("genus", "species"),
    sep = " "
  ) |>
  mutate(
    genus = if_else(
      !(genus %in% c(
        "Streptococcus", "Salmonella", "Staphylococcus", "Diplococcus"
      )),
      "other",
      genus
    )
  ) |>
  ggplot(aes(
    x = neomycin,
    y = penicillin
  )) +
  geom_point(
    mapping = aes(color = genus),
    size = 5
  ) +
  theme_common() +
  scale_x_log10() +
  scale_y_log10() +
  geom_hline(yintercept = 0.1) +
  geom_vline(xintercept = 0.1) +
  labs(
    title = "MIC values for neomycin vs pencillin"
  )
```

    ## Warning: Expected 2 pieces. Additional pieces discarded in 1 rows [10].

![](c05-antibiotics-assignment_files/figure-gfm/q1.4.3-1.png)<!-- -->

#### Visual 5 (Some variables)

In this visual you may show a *subset* of the variables (`penicillin`,
`streptomycin`, `neomycin`, `gram`), but you must still show *all 16
bacteria*.

Note that your visual must be *qualitatively different* from *all* of
your other visuals.

``` r
# WRITE YOUR CODE HERE
df_antibiotics |>
  pivot_longer(
    cols = c(penicillin, streptomycin, neomycin),
    names_to = "antibiotic",
    values_to = "mic"
  ) |>
  ggplot(aes(x = mic, color = antibiotic, linetype = gram)) +
  geom_density() +
  theme_common() +
  scale_x_log10() +
  geom_vline(xintercept = 0.1) +
  # facet_grid(gram ~ .) +
  labs(
    title = "Density of different MIC values across gram negative and positive bacteria"
  )
```

![](c05-antibiotics-assignment_files/figure-gfm/q1.5-1.png)<!-- -->

### **q2** Assess your visuals

There are **two questions** below; use your five visuals to help answer
both Guiding Questions. Note that you must also identify which of your
five visuals were most helpful in answering the questions.

*Hint 1*: It’s possible that *none* of your visuals is effective in
answering the questions below. You may need to revise one or more of
your visuals to answer the questions below!

*Hint 2*: It’s **highly unlikely** that the same visual is the most
effective at helping answer both guiding questions. **Use this as an
opportunity to think about why this is.**

#### Guiding Question 1

> How do the three antibiotics vary in their effectiveness against
> bacteria of different genera and Gram stain?

*Observations* - What is your response to the question above? - Neomycin
and streptomycin seem to be similar to each other in their effectiveness
against different bacteria, in contrast from penicillin. However,
streptomycin seems to be generally less effective than neomycin - there
are many bacteria for which neomycin’s MIC value is lower than 0.1,
while streptomycin’s MIC is not lower than 0.1. - Penicillin is very
ineffective for gram negative bacteria (all MIC values are greater than
0.1) and very effective for gram positive bacteria (almost all MIC
values are below 0.1). - Which of your visuals above (1 through 5) is
**most effective** at helping to answer this question? - Visual 2 -
Why? - From visual 2, it was visible which bacteria a specific
antibiotic was effective or ineffective against, and whether those
bacteria are gram positive or negative.

#### Guiding Question 2

In 1974 *Diplococcus pneumoniae* was renamed *Streptococcus pneumoniae*,
and in 1984 *Streptococcus fecalis* was renamed *Enterococcus fecalis*
\[2\].

> Why was *Diplococcus pneumoniae* was renamed *Streptococcus
> pneumoniae*?

*Observations* - What is your response to the question above? - It has a
similar antibiotic response to other Streptococcus bacteria. This may
signify a difference in internal biological structure - since different
antibiotics work in different ways, two bateria with similar structure
are likely to have similar responses (and thus close MIC values) to
certain antibiotics. - Which of your visuals above (1 through 5) is
**most effective** at helping to answer this question? Visual 4 - Why? -
Visual 4 shows that Diplococcus pneumoniae’s response to antibiotics
closely matches the responses of other Streptococcus bacteria.

# References

<!-- -------------------------------------------------- -->

\[1\] Neomycin in skin infections: A new topical antibiotic with wide
antibacterial range and rarely sensitizing. Scope. 1951;3(5):4-7.

\[2\] Wainer and Lysen, “That’s Funny…” *American Scientist* (2009)
[link](https://www.americanscientist.org/article/thats-funny)
