R, CRAN, RStudio Server versions correspondance
================

In order to get coherent versioned Rocker containers, versions of R, R
packages, RStudio Server, and TeX packages are match on a time scale by
default.

For information about old images with 3.X.X tags, please check [the
`rocker-org/rocker-versioned`
repository](https://github.com/rocker-org/rocker-versioned/blob/master/VERSIONS.md).

## Rules

-   Ubuntu version is the latest Ubuntu LTS version when that R version
    was released.
-   CRAN date is the date of the last CRAN snapshot in the era when that
    R version was the latest.
    -   If that R version is the latest, the CRAN date will not be set
        and the latest packages will always be installed.
-   RStudio version is the latest stable RStudio version of the era when
    that R version was the latest.
    -   If a new RStudio is released when that R version is the latest,
        the configuration will be updated to install the new RStudio.
-   CTAN date is the day before the next R version release date.
    -   If that R version is the latest, the CTAN date will not be set
        and the latest packages will always be installed.

## Versions

| R version | R release date | Ubuntu version | CRAN date  | RStudio version |
|:----------|:---------------|:---------------|:-----------|:----------------|
| 4.0.0     | 2020-04-24     | 20.04 LTS      | 2020-06-04 | 1.3.959         |
| 4.0.1     | 2020-06-06     | 20.04 LTS      | 2020-06-18 | 1.3.959         |
| 4.0.2     | 2020-06-22     | 20.04 LTS      | 2020-10-09 | 1.3.1093        |
| 4.0.3     | 2020-10-10     | 20.04 LTS      | 2021-02-11 | 1.4.1106        |
| 4.0.4     | 2021-02-15     | 20.04 LTS      | 2021-03-30 | 1.4.1106        |
| 4.0.5     | 2021-03-31     | 20.04 LTS      | 2021-05-17 | 1.4.1106        |
| 4.1.0     | 2021-05-18     | 20.04 LTS      | 2021-08-09 | 1.4.1717        |
| 4.1.1     | 2021-08-10     | 20.04 LTS      | 2021-10-29 | 2021.09.0+351   |
| 4.1.2     | 2021-11-01     | 20.04 LTS      | 2022-03-09 | 2022.02.0+443   |
| 4.1.3     | 2022-03-10     | 20.04 LTS      |            | 2022.02.1+461   |

*Note: This table was generated from the latest definition files in the
source repository, so the container images that were built and pushed
may have different values set. Please check the individual reports on
this wiki for the actual contents of the images.*
