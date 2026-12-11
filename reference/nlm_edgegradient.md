# nlm_edgegradient

Simulates an edge-gradient neutral landscape model.

## Usage

``` r
nlm_edgegradient(
  ncol,
  nrow,
  resolution = 1,
  direction = NA,
  user_seed = NULL,
  rescale = TRUE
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

- direction:

  \[`numerical(1)`\]  
  Direction of the gradient (between 0 and 360 degrees), if unspecified
  the direction is randomly determined.

- user_seed:

  \[`numerical(1)`\]  
  Set random seed for the simulation.

- rescale:

  \[`logical(1)`\]  
  If `TRUE` (default), the values are rescaled between 0-1.

## Value

SpatRaster

## Details

Simulates a linear gradient orientated on a specified or random
direction that has a central peak running perpendicular to the gradient
direction.

## References

Travis JMJ, Dytham C (2004). “A Method for Simulating Patterns of
Habitat Availability at Static and Dynamic Range Margins.” *Oikos*,
**104**(2), 410–416. ISSN 0030-1299, 1600-0706.
[doi:10.1111/j.0030-1299.2004.12486.x](https://doi.org/10.1111/j.0030-1299.2004.12486.x)
.

## See also

[`nlm_distancegradient`](https://docs.ropensci.org/NLMR/reference/nlm_distancegradient.md),
[`nlm_planargradient`](https://docs.ropensci.org/NLMR/reference/nlm_planargradient.md)

## Examples

``` r

# simulate an edge gradient
edge_gradient <- nlm_edgegradient(ncol = 100, nrow = 100, direction = 80)

if (FALSE) { # \dontrun{
# visualize the NLM
terra::plot(edge_gradient)
} # }
```
