# nlm_randomcluster

Simulates a random cluster nearest-neighbour neutral landscape.

## Usage

``` r
nlm_randomcluster(
  ncol,
  nrow,
  resolution = 1,
  p,
  ai = c(0.5, 0.5),
  neighbourhood = 4,
  user_seed = NULL,
  rescale = TRUE
)
```

## Arguments

- ncol:

  \[`integer(1)`\]  
  Number of columns forming the raster.

- nrow:

  \[`integer(1)`\]  
  Number of rows forming the raster.

- resolution:

  \[`numerical(1)`\]  
  Resolution of the raster in metres.

- p:

  \[`numerical(1)`\]  
  Probability, from 0 to 1, that a cell is initially selected to form a
  cluster.

- ai:

  Finite, non-negative weights with a positive sum for assigning cluster
  types. This directly controls the number of types via the given
  length.

- neighbourhood:

  \[`numerical(1)`\]  
  Clusters are defined using a set of neighbourhood structures, 4
  (Rook's or von Neumann neighbourhood) (default), 8 (Queen's or Moore
  neighbourhood).

- user_seed:

  \[`numerical(1)`\]  
  Set random seed for the simulation.

- rescale:

  \[`logical(1)`\]  
  If `TRUE` (default), the values are rescaled between 0-1.

## Value

SpatRaster with class labels, ranging from 0-1 if `rescale = TRUE`.

## Details

This is an adaptation of the modified random clusters algorithm by Saura
and Martínez-Millán (2000) . Each cluster is assigned a class at random
using the weights in `ai`. The final class proportions can vary between
simulations.

## References

Saura S, Martínez-Millán J (2000). “Landscape Patterns Simulation with a
Modified Random Clusters Method.” *Landscape Ecology*, **15**(7),
661–678.
[doi:10.1023/A:1008107902848](https://doi.org/10.1023/A%3A1008107902848)
.

## Examples

``` r
# simulate random clustering
random_cluster <- nlm_randomcluster(ncol = 30, nrow = 30,
                                    p = 0.4,
                                    ai = c(0.25, 0.25, 0.5))
if (FALSE) { # \dontrun{
# visualize the NLM
terra::plot(random_cluster)
} # }
```
