# nlm_gaussianfield

Simulates a spatially correlated random field (Gaussian random field) as
a neutral landscape model.

## Usage

``` r
nlm_gaussianfield(
  ncol,
  nrow,
  resolution = 1,
  autocorr_range = 10,
  mag_var = 5,
  nug = 0.2,
  mean = 0.5,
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

- autocorr_range:

  \[`numerical(1)`\]  
  Scale (in raster cells) of spatial autocorrelation.

- mag_var:

  \[`numerical(1)`\]  
  Magnitude of variation over the entire landscape. This is the variance
  of the spatially correlated field.

- nug:

  \[`numerical(1)`\]  
  Magnitude of fine-scale variation (independent cell-level variance).
  Smaller values lead to more homogeneous landscapes.

- mean:

  \[`numerical(1)`\]  
  Mean value over the field.

- user_seed:

  \[`numerical(1)`\]  
  Set random seed for the simulation.

- rescale:

  \[`logical(1)`\]  
  If `TRUE` (default), the values are rescaled between 0 and 1.

## Value

A `SpatRaster`.

## Details

Gaussian random fields are a collection of random numbers on a spatially
discrete set of coordinates (landscape raster). Natural sciences often
apply them with spatial autocorrelation, meaning that distant cells tend
to be more distinct from one another than closer cells.

## References

Dietrich CR, Newsam GN (1997). “Fast and Exact Simulation of Stationary
Gaussian Processes through Circulant Embedding of the Covariance
Matrix.” *SIAM Journal on Scientific Computing*, **18**(4), 1088–1107.
ISSN 1064-8275, 1095-7197.
[doi:10.1137/S1064827592240555](https://doi.org/10.1137/S1064827592240555)
.

Kéry M, Royle JA (2021). “Spatial Models of Distribution and Abundance.”
In *Applied Hierarchical Modeling in Ecology: Analysis of Distribution,
Abundance and Species Richness in R and BUGS. Volume 2: Dynamic and
Advanced Models*, chapter 9, 527–580. Academic Press.
[doi:10.1016/B978-0-12-809585-0.00009-0](https://doi.org/10.1016/B978-0-12-809585-0.00009-0)
.

## Examples

``` r
# simulate random gaussian field
gaussian_field <- nlm_gaussianfield(ncol = 90, nrow = 90,
                                    autocorr_range = 60,
                                    mag_var = 8,
                                    nug = 5)

if (FALSE) { # \dontrun{
# visualize the NLM
terra::plot(gaussian_field)
} # }
```
