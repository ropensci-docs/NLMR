# nlm_percolation

Generates a random percolation neutral landscape model.

## Usage

``` r
nlm_percolation(ncol, nrow, resolution = 1, prob = 0.5, user_seed = NULL)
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

- prob:

  \[`numerical(1)`\]  
  Probability value for setting a cell to 1.

- user_seed:

  \[`numerical(1)`\]  
  Set random seed for the simulation.

## Value

SpatRaster

## Details

The simulation of a random percolation map is accomplished in two steps:

- Initialization::

  Setup matrix of size (`ncol`\*`nrow`).

- Map generation::

  For each cell in the matrix a single uniformly distributed random
  number is generated and tested against a probability `prob`. If the
  random number is smaller than `prob`, the cell is set to TRUE; if it
  is higher the cell is set to FALSE.

## References

Gardner RH, O'Neill RV, Turner MG, Dale VH (1989). “Quantifying
Scale-Dependent Effects of Animal Movement with Simple Percolation
Models.” *Landscape Ecology*, **3**(3-4), 217–227. ISSN 0921-2973,
1572-9761. [doi:10.1007/BF00131540](https://doi.org/10.1007/BF00131540)
.

Gustafson EJ, Parker GR (1992). “Relationships between Landcover
Proportion and Indices of Landscape Spatial Pattern.” *Landscape
Ecology*, **7**(2), 101–110. ISSN 0921-2973, 1572-9761.
[doi:10.1007/BF02418941](https://doi.org/10.1007/BF02418941) .

## Examples

``` r
# simulate percolation model
percolation <- nlm_percolation(ncol = 100, nrow = 100, prob = 0.5)
if (FALSE) { # \dontrun{
# visualize the NLM
terra::plot(percolation)
} # }
```
