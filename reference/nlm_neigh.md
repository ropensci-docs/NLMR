# nlm_neigh

Create a neutral landscape model with categories and clustering based on
neighborhood characteristics.

## Usage

``` r
nlm_neigh(
  ncol,
  nrow,
  resolution = 1,
  p_neigh,
  p_empty,
  categories = 3,
  neighbourhood = 4,
  proportions = NA,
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

- p_neigh:

  \[`numerical(1)`\]  
  Probability of assigning a category to a cell with a positive-valued
  neighbor. Must be greater than zero and at most one.

- p_empty:

  \[`numerical(1)`\]  
  Probability a cell receives a value if all neighbors have no value
  (i.e. zero). Must be greater than zero and at most one.

- categories:

  \[`numerical(1)`\]  
  Number of categories used.

- neighbourhood:

  \[`numerical(1)`\]  
  The neighbourhood used to determined adjacent cells: \`8 ("Moore")\`
  takes the eight surrounding cells, while \`4 ("Von-Neumann")\` takes
  the four adjacent cells (i.e. left, right, upper and lower cells).

- proportions:

  \[`vector(1)`\]  
  The algorithm uses uniform proportions for each category by default. A
  non-negative vector with one value per category and a sum of one can
  be used for other distributions.

- user_seed:

  \[`numerical(1)`\]  
  Set random seed for the simulation.

- rescale:

  \[`logical(1)`\]  
  If `TRUE` (default), the values are rescaled between 0-1.

## Value

SpatRaster

## Details

The algorithm draws a random cell and assigns it to the current category
with probability `p_neigh` when any neighbor has a positive value, and
with probability `p_empty` otherwise. Neighborhoods wrap across the
raster edges. To create clustered neutral landscape models, `p_empty`
should be (significantly) smaller than `p_neigh`. By default, the
Von-Neumann-neighborhood is used to check adjacent cells. The algorithm
starts with the highest categorical value. If the proportion of cells
with this value is reached, the categorical value is reduced by 1. By
default, a uniform distribution of the categories is applied.

## References

Scherer C, Jeltsch F, Grimm V, Blaum N (2016). “Merging Trait-Based and
Individual-Based Modelling: An Animal Functional Type Approach to
Explore the Responses of Birds to Climatic and Land Use Changes in
Semi-Arid African Savannas.” *Ecological Modelling*, **326**, 75–89.
ISSN 03043800.
[doi:10.1016/j.ecolmodel.2015.07.005](https://doi.org/10.1016/j.ecolmodel.2015.07.005)
.

## Examples

``` r
# simulate neighborhood model
neigh_raster <- nlm_neigh(ncol = 50, nrow = 50, p_neigh = 0.7, p_empty = 0.1,
                    categories = 5, neighbourhood = 4)

if (FALSE) { # \dontrun{
# visualize the NLM
terra::plot(neigh_raster)
} # }
```
