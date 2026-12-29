# Problem sets — Statistical Modelling (BAM), Spring 2027

Student R Markdown files for Problem Set 0 and Problem Sets 1–7. Solutions are not in this repository.

| Set | File |
|---|---|
| PS0. Working with Rmd files | `PS0-rmd-workflow/PS0-rmd-workflow-student.Rmd` |
| PS1. Likelihood | `PS1-likelihood/PS1-likelihood-student.Rmd` |
| PS2. Linear models | `PS2-linear-models/PS2-linear-models-student.Rmd` |
| PS3. GLMs | `PS3-glm/PS3-glm-student.Rmd` |
| PS4. Mixed models | `PS4-mixed-models/PS4-mixed-models-student.Rmd` |
| PS5. Smoothing and splines | `PS5-smoothing/PS5-smoothing-student.Rmd` |
| PS6. GAMs and GAMMs | `PS6-gams/PS6-gams-student.Rmd` |
| PS7. Survival | `PS7-survival/PS7-survival-student.Rmd` |

## Where to knit

Use **Posit Cloud** ([https://posit.cloud](https://posit.cloud)). It already has R and RStudio in the browser, so you do not need to install them on your laptop.

1. Create a Posit Cloud account and a new project.
2. Upload the `*-student.Rmd` file, or clone this repository into the project.
3. Open the `.Rmd` and click **Knit**.

A local RStudio installation also works, but Posit Cloud is the recommended setup for this course.

## Libraries needed to compile the PDF

Knitting a PDF needs R, the packages below, and a LaTeX installation. On Posit Cloud, run this once in the Console:

```r
install.packages(c("rmarkdown", "knitr", "tinytex",
                   "MASS", "lme4", "nlme", "mgcv", "survival"))
tinytex::install_tinytex()
```

`rmarkdown` and `knitr` knit every file. `tinytex` provides LaTeX for the PDF. The other packages are used by individual sets:

| Set | Extra packages |
|---|---|
| PS0, PS2 | none beyond `rmarkdown`, `knitr` and LaTeX |
| PS1, PS3, PS5 | `MASS` |
| PS4 | `lme4`, `nlme` |
| PS5, PS6 | `mgcv` |
| PS6 | `nlme` |
| PS7 | `survival` |

The data sets are already in R (`datasets`) or in those packages. You do not need to download a separate data file.

If **Knit** fails, read the first error. A missing package is fixed with `install.packages("name")`. A missing LaTeX installation is fixed with `tinytex::install_tinytex()`.

## How to work

1. Open the `*-student.Rmd` file in Posit Cloud.
2. Write both student names at the top.
3. Put each answer in the answer chunk. Keep `echo=TRUE`.
4. Click **Knit** and check the PDF: names, code, numbers, figures and written answers.
5. Each student submits their own PDF on Blackboard. Submit the PDF, not the `.Rmd`.

Start with PS0. It uses the Session 1 and Session 2 slide examples and shows the submission workflow used from PS1 onwards.

A number without a justification is incomplete. Where R is used, a hint or starter chunk is given.
