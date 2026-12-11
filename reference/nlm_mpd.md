# nlm_mpd

Simulates a midpoint displacement neutral landscape model.

## Usage

``` r
nlm_mpd(
  ncol,
  nrow,
  resolution = 1,
  roughness = 0.5,
  rand_dev = 1,
  user_seed = NULL,
  torus = FALSE,
  rescale = TRUE,
  verbose = TRUE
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

- roughness:

  \[`numerical(1)`\]  
  Controls the level of spatial autocorrelation (!= Hurst exponent)

- rand_dev:

  \[`numerical(1)`\]  
  Initial standard deviation for the displacement step (default == 1),
  sets the scale of the overall variance in the resulting landscape.

- user_seed:

  \[`numerical(1)`\]  
  Set random seed for the simulation.

- torus:

  \[`logical(1)`\]  
  Logical value indicating whether the algorithm should be simulated on
  a torus (default FALSE)

- rescale:

  \[`logical(1)`\]  
  If `TRUE` (default), the values are rescaled between 0-1.

- verbose:

  \[`logical(1)`\]  
  If `TRUE` (default), the user gets a warning when the output
  dimensions differ from those requested.

## Value

SpatRaster

## Details

This is a variant of the diamond-square midpoint displacement algorithm.

- Initialization:

  Set up a square working grid. Afterwards, assign a random value to the
  four corners of the matrix.

- Diamond step:

  Fill the centres of squares using nearby grid values plus a random
  displacement.

- Square step:

  Fill the centres of diamonds in the same way.

The output is square, with the largest odd side length at most
`max(ncol, nrow)`. The displacement scale is multiplied by `roughness`
between iterations.

## References

Peitgen H, Saupe D (eds.) (1988). *The Science of Fractal Images*.
Springer, New York. ISBN 978-1-4612-3784-6.
[doi:10.1007/978-1-4612-3784-6](https://doi.org/10.1007/978-1-4612-3784-6)
.

Wikipedia contributors (n.d.). “Diamond-Square Algorithm.”
<https://en.wikipedia.org/wiki/Diamond-square_algorithm>.

## Examples

``` r

# simulate midpoint displacement
midpoint_displacememt <- nlm_mpd(ncol = 100,
                                 nrow = 100,
                                 roughness = 0.3)
#> Warning: nlm_mpd changed the requested raster dimensions.
if (FALSE) { # \dontrun{
# visualize the NLM
terra::plot(midpoint_displacememt)
} # }
```
