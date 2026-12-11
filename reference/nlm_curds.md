# nlm_curds

Simulates a random curd neutral landscape model with optional wheys.

## Usage

``` r
nlm_curds(
  curds,
  recursion_steps,
  wheyes = NULL,
  resolution = 1,
  user_seed = NULL
)
```

## Arguments

- curds:

  \[`numerical(x)`\]  
  Fraction of existing habitat to keep at each level, between 0 and 1.

- recursion_steps:

  \[`numerical(x)`\]  
  Vector of successive cutting steps for the blocks (split each block
  into `x` subdivisions along each axis).

- wheyes:

  \[`numerical(x)`\]  
  Fraction of matrix to turn into habitat, with one value between 0 and
  1 per level.

- resolution:

  \[`numerical(1)`\]  
  Resolution of the resulting raster in metres.

- user_seed:

  \[`numerical(1)`\]  
  Set random seed for the simulation.

## Value

SpatRaster

## Details

Random curdling recursively subdivides the plane into blocks. At each
level, a fraction of the existing habitat stays habitat and the rest
becomes matrix.

The optional argument (`wheyes`) allows wheys to be added, in which a
set proportion of cells that were declared matrix (value == FALSE)
during recursion, are now set as habitat cells (value == TRUE).

Note that you can not set ncol and nrow with this landscape algorithm.
The raster is square with `prod(recursion_steps)` cells per side.

## References

O'Neill RV, Gardner RH, Turner MG (1992). “A Hierarchical Neutral Model
for Landscape Analysis.” *Landscape Ecology*, **7**(1), 55–61. ISSN
0921-2973, 1572-9761.
[doi:10.1007/BF02573957](https://doi.org/10.1007/BF02573957) .

Keitt TH (2000). “Spectral Representation of Neutral Landscapes.”
*Landscape Ecology*, **15**(5), 479–493.
[doi:10.1023/A:1008193015770](https://doi.org/10.1023/A%3A1008193015770)
.

## Examples

``` r

# simulate random curdling
(random_curdling <- nlm_curds(curds = c(0.5, 0.3, 0.6),
                              recursion_steps = c(32, 6, 2)))
#> class       : SpatRaster
#> size        : 384, 384, 1  (nrow, ncol, nlyr)
#> resolution  : 1, 1  (x, y)
#> extent      : 0, 384, 0, 384  (xmin, xmax, ymin, ymax)
#> coord. ref. : Cartesian (Meter)
#> source(s)   : memory
#> name        : layer
#> min value   : FALSE
#> max value   :  TRUE

# simulate wheyed curdling
(wheyed_curdling <- nlm_curds(curds = c(0.5, 0.3, 0.6),
                              recursion_steps = c(32, 6, 2),
                              wheyes = c(0.1, 0.05, 0.2)))
#> class       : SpatRaster
#> size        : 384, 384, 1  (nrow, ncol, nlyr)
#> resolution  : 1, 1  (x, y)
#> extent      : 0, 384, 0, 384  (xmin, xmax, ymin, ymax)
#> coord. ref. : Cartesian (Meter)
#> source(s)   : memory
#> name        : layer
#> min value   : FALSE
#> max value   :  TRUE
if (FALSE) { # \dontrun{
# Visualize the NLMs
terra::plot(random_curdling)
terra::plot(wheyed_curdling)
} # }
```
