# NLMR

**NLMR** is an `R` package for simulating **n**eutral **l**andscape
**m**odels (NLMs). Designed to be a generic framework like
[NLMpy](https://pypi.org/project/nlmpy/) (Etherington et al. 2015), it
leverages the ability to simulate the most common NLMs that are
described in the ecological literature. **NLMR** uses the **terra**
package and returns simulations as `SpatRaster` objects, thus ensuring
direct compatibility with common GIS tasks and a flexible and simple
usage. Furthermore, it simulates NLMs within a self-contained,
reproducible framework.

## Installation

Install the development version from GitHub.

``` r

# install.packages("remotes")
remotes::install_github("ropensci/NLMR")
```

## Example

Each neutral landscape model is simulated with a single function (all
starting with `nlm_`) in **NLMR**, e.g.:

``` r

random_cluster <- NLMR::nlm_randomcluster(nrow = 100,
                                          ncol = 100,
                                          p    = 0.5,
                                          ai   = c(0.3, 0.6, 0.1),
                                          rescale = FALSE)

random_curdling <- NLMR::nlm_curds(curds = c(0.5, 0.3, 0.6),
                                   recursion_steps = c(32, 6, 2))


midpoint_displacement <- NLMR::nlm_mpd(ncol = 101,
                                       nrow = 101,
                                       roughness = 0.61)
```

## Overview

**NLMR** supplies 15 NLM algorithms, with several options to simulate
derivatives of them. The algorithms differ from each other in spatial
autocorrelation, from no autocorrelation (random NLM) to a constant
gradient (planar gradients).

| Function | description | reference |
|:---|:---|:---|
| nlm_percolation | Binary landscapes from thresholded random draws. | Gardner et al. (1989) |
| nlm_neigh | Categorical landscapes shaped by neighbourhood effects. | Scherer et al. (2016) |
| nlm_randomcluster | Nearest-neighbour random clusters. | Saura and Martínez-Millán (2000) |
| nlm_randomrectangularcluster | Overlapping rectangular clusters. | Gustafson and Parker (1992) |
| nlm_gaussianfield | Spatially correlated Gaussian random fields. | Dietrich and Newsam (1997) |
| nlm_curds | Recursive curdling with optional wheying. | O’Neill, Gardner, and Turner (1992); Keitt (2000) |
| nlm_fbm | Fractional Brownian motion surfaces. | Stein (2002) |
| nlm_mpd | Midpoint displacement surfaces. | Peitgen and Saupe (1988) |
| nlm_distancegradient | Distance gradients measured from a rectangular origin. | Etherington, Holland, and O’Sullivan (2015) |
| nlm_edgegradient | Directional gradients with a central peak. | Travis and Dytham (2004) |
| nlm_planargradient | Linear gradients in a specified or random direction. | Palmer (1992) |
| nlm_random | Independent random values drawn for each cell. | With and Crist (1995) |
| nlm_mosaicfield | Sums of Poisson line mosaics with a Gaussian option. | Schwab, Schlather, and Potthoff (2017) |
| nlm_mosaicgibbs | Inhibited point-pattern tessellations. | Gaucherel (2008) (inspired by Method 2) |
| nlm_mosaictess | Voronoi tessellations from random seed points. | Gaucherel (2008), Method 1 |

## Algorithm examples

Example outputs for the algorithms implemented in `NLMR`.

![](reference/figures/README-algorithm-gallery-1.png)

## Meta

- Please [report any issues or
  bugs](https://github.com/ropensci/NLMR/issues/new/).
- License: GPL3
- Get citation information for `NLMR` (Sciaini et al. 2018) in R by
  running `citation(package = 'NLMR')`.
- We are very open to contributions - if you are interested check out
  our [Contributor
  Guidelines](https://docs.ropensci.org/NLMR/CONTRIBUTING.md).
  - Please note that this project is released with a [Contributor Code
    of Conduct](https://docs.ropensci.org/NLMR/CONDUCT.md). By
    participating in this project you agree to abide by its terms.

## References

Etherington, Thomas R., E. Penelope Holland, and David O’Sullivan. 2015.
“NLMpy: A Python Software Package for the Creation of Neutral Landscape
Models Within a General Numerical Framework.” *Methods in Ecology and
Evolution* 6 (2): 164–68. <https://doi.org/10.1111/2041-210X.12308>.

Sciaini, Marco, Matthias Fritsch, Cédric Scherer, and Craig Eric
Simpkins. 2018. “NLMR and Landscapetools: An Integrated Environment for
Simulating and Modifying Neutral Landscape Models in R.” *Methods in
Ecology and Evolution* 9 (11): 2240–48.
<https://doi.org/10.1111/2041-210X.13076>.
