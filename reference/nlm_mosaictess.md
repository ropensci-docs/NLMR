# nlm_mosaictess

Simulate a neutral landscape model using the tessellation approach
introduced in Gaucherel (2008) .

## Usage

``` r
nlm_mosaictess(
  ncol,
  nrow,
  resolution = 1,
  germs,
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

- germs:

  \[`numerical(1)`\]  
  Number of points used to form the Voronoi polygons (at least two).
  Each point defines a polygon covering the part of the landscape
  closest to it.

- user_seed:

  \[`numerical(1)`\]  
  Set random seed for the simulation.

- rescale:

  \[`logical(1)`\]  
  If `TRUE` (default), the values are rescaled between 0-1.

## Value

SpatRaster

## Details

`nlm_mosaictess` offers the first option of simulating a neutral
landscape model described in Gaucherel (2008) . It generates a random
point pattern (germs) with an independent distribution and uses the
Voronoi tessellation to simulate mosaic landscapes.

## References

Gaucherel C (2008). “Neutral Models for Polygonal Landscapes with Linear
Networks.” *Ecological Modelling*, **219**(1-2), 39–48. ISSN 03043800.
[doi:10.1016/j.ecolmodel.2008.07.028](https://doi.org/10.1016/j.ecolmodel.2008.07.028)
.

## Examples

``` r
# simulate polygonal landscapes
mosaictess <- nlm_mosaictess(ncol = 30, nrow = 60, germs = 200)

if (FALSE) { # \dontrun{
# visualize the NLM
terra::plot(mosaictess)
} # }
```
