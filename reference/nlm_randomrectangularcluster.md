# nlm_randomrectangularcluster

Simulates a random rectangular clusters neutral landscape model with
values ranging 0-1.

## Usage

``` r
nlm_randomrectangularcluster(
  ncol,
  nrow,
  resolution = 1,
  minl,
  maxl,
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

- minl:

  \[`numerical(1)`\]  
  The minimum possible width and height for each random rectangular
  cluster.

- maxl:

  \[`numerical(1)`\]  
  The maximum possible width and height for each random rectangular
  cluster.

- user_seed:

  \[`numerical(1)`\]  
  Set random seed for the simulation.

- rescale:

  \[`logical(1)`\]  
  If `TRUE` (default), the values are rescaled between 0-1.

## Value

SpatRaster

## Details

The random rectangular cluster algorithm starts to fill a raster
randomly with rectangles defined by `minl` and `maxl` until the surface
of the landscape is completely covered. This is one type of realisation
of a "falling/dead leaves" algorithm, for more details see Galerne and
Gousseau (2012) .

## References

Gustafson EJ, Parker GR (1992). “Relationships between Landcover
Proportion and Indices of Landscape Spatial Pattern.” *Landscape
Ecology*, **7**(2), 101–110. ISSN 0921-2973, 1572-9761.
[doi:10.1007/BF02418941](https://doi.org/10.1007/BF02418941) .

Galerne B, Gousseau Y (2012). “The Transparent Dead Leaves Model.”
*Advances in Applied Probability*, **44**(1), 1–20. ISSN 0001-8678,
1475-6064.
[doi:10.1239/aap/1331216642](https://doi.org/10.1239/aap/1331216642) .

## Examples

``` r
# simulate random rectangular cluster
randomrectangular_cluster <- nlm_randomrectangularcluster(ncol = 50,
                                                          nrow = 30,
                                                          minl = 5,
                                                          maxl = 10)
if (FALSE) { # \dontrun{
# visualize the NLM
terra::plot(randomrectangular_cluster)
} # }
```
