# nlm_mosaicfield

Simulates a mosaic random field neutral landscape model.

## Usage

``` r
nlm_mosaicfield(
  ncol,
  nrow,
  resolution = 1,
  n = 20,
  mosaic_mean = 0.5,
  mosaic_sd = 0.5,
  user_seed = NULL,
  collect = FALSE,
  infinit = FALSE,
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

- n:

  \[`numerical(1)`\]  
  Number of steps over which the mosaic random field algorithm is run.
  Use `NA` with `infinit = TRUE` to simulate only the infinite field.

- mosaic_mean:

  \[`numerical(1)`\]  
  Mean value of the mosaic displacement distribution

- mosaic_sd:

  \[`numerical(1)`\]  
  Standard deviation of the mosaic displacement distribution

- user_seed:

  \[`numerical(1)`\]  
  Set random seed for the simulation.

- collect:

  \[`logical(1)`\]  
  The returned list includes a `SpatRaster` containing the cumulative
  field after each step from 1 through `n`. These fields are not
  normalized by the number of steps.

- infinit:

  \[`logical(1)`\]  
  If `TRUE`, simulate a Gaussian field with fixed exponential spatial
  correlation. `mosaic_mean` and `mosaic_sd` apply to the finite sum.

- rescale:

  \[`logical(1)`\]  
  If `TRUE` (default), the values are rescaled between 0-1.

## Value

SpatRaster or List with SpatRasters

## References

Schwab D, Schlather M, Potthoff J (2017). “A General Class of Mosaic
Random Fields.”
[doi:10.48550/arXiv.1709.01441](https://doi.org/10.48550/arXiv.1709.01441)
. 1709.01441.

Baddeley A, Rubak E, Turner R (2015). *Spatial Point Patterns:
Methodology and Applications with R*. Chapman and Hall/CRC. ISBN
978-0-429-16170-4. [doi:10.1201/b19708](https://doi.org/10.1201/b19708)
.

## Examples

``` r
# simulate mosaic random field
mosaic_field <- nlm_mosaicfield(ncol = 100,
                                nrow = 200,
                                n = NA,
                                infinit = TRUE,
                                collect = FALSE)
if (FALSE) { # \dontrun{
# visualize the NLM
terra::plot(mosaic_field)
} # }
```
