# nlm_fbm

Creates a two-dimensional fractional Brownian motion neutral landscape
model.

## Usage

``` r
nlm_fbm(
  ncol,
  nrow,
  resolution = 1,
  fract_dim = 1,
  user_seed = NULL,
  rescale = TRUE,
  ...
)
```

## Arguments

- ncol:

  \[`numerical(1)`\]  
  Number of columns forming the raster.

- nrow:

  \[`numerical(1)`\]  
  Number of rows forming the raster.

- resolution:

  \[`numerical(1)`\]  
  Resolution of the raster in metres.

- fract_dim:

  \[`numerical(1)`\]  
  Smoothness parameter in (0, 2\].

- user_seed:

  \[`numerical(1)`\]  
  Set random seed for the simulation.

- rescale:

  \[`logical(1)`\]  
  If `TRUE` (default), the values are rescaled between 0 and 1.

- ...:

  Additional arguments are ignored.

## Value

A `SpatRaster`.

## Details

Neutral landscapes are generated using fractional Brownian motion, an
extension of Brownian motion in which the amount of correlation between
steps is controlled by `fract_dim`. A high value of `fract_dim` produces
a smooth surface, while a low value produces a rough one. At
`fract_dim = 2`, the surface is a plane with random slopes. When
`rescale = FALSE`, the upper-left cell is zero and the variance of the
difference between two cells at distance \\d\\ (in cells) is \\2
d^\alpha\\, where \\\alpha\\ is `fract_dim`.

## References

Travis JMJ, Dytham C (2004). “A Method for Simulating Patterns of
Habitat Availability at Static and Dynamic Range Margins.” *Oikos*,
**104**(2), 410–416. ISSN 0030-1299, 1600-0706.
[doi:10.1111/j.0030-1299.2004.12486.x](https://doi.org/10.1111/j.0030-1299.2004.12486.x)
.

Stein ML (2002). “Fast and Exact Simulation of Fractional Brownian
Surfaces.” *Journal of Computational and Graphical Statistics*,
**11**(3), 587–599. ISSN 1061-8600, 1537-2715.
[doi:10.1198/106186002466](https://doi.org/10.1198/106186002466) .

## Examples

``` r
# simulate fractional Brownian motion
fbm_raster <- nlm_fbm(ncol = 20, nrow = 30, fract_dim = 0.8)

if (FALSE) { # \dontrun{
# visualize the NLM
terra::plot(fbm_raster)
} # }
```
