# nlm_mosaicgibbs

Simulate a Voronoi tessellation from points placed with a minimum
separation.

## Usage

``` r
nlm_mosaicgibbs(
  ncol,
  nrow,
  resolution = 1,
  germs,
  R,
  patch_classes,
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

- R:

  \[`numerical(1)`\]  
  Non-negative minimum separation between germs, measured in grid cells.

- patch_classes:

  \[`numerical(1)`\]  
  Number of classes for germs, between 1 and `germs`.

- user_seed:

  \[`numerical(1)`\]  
  Set random seed for the simulation.

- rescale:

  \[`logical(1)`\]  
  If `TRUE` (default), the values are rescaled between 0-1.

## Value

SpatRaster

## Details

Points are placed by simple sequential inhibition, inspired by the
second method in Gaucherel (2008) .

## References

Gaucherel C (2008). “Neutral Models for Polygonal Landscapes with Linear
Networks.” *Ecological Modelling*, **219**(1-2), 39–48. ISSN 03043800.
[doi:10.1016/j.ecolmodel.2008.07.028](https://doi.org/10.1016/j.ecolmodel.2008.07.028)
.

## Examples

``` r
# simulate polygonal landscapes
mosaicgibbs <- nlm_mosaicgibbs(ncol = 40,
                              nrow = 30,
                              germs = 20,
                              R = 0.02,
                              patch_classes = 12)

if (FALSE) { # \dontrun{
# visualize the NLM
terra::plot(mosaicgibbs)
} # }
```
