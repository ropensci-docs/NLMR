# landscape_classify

Classify continuous landscapes into landscapes with discrete classes

## Usage

``` r
landscape_classify(
  x,
  n = NULL,
  weighting = NULL,
  level_names = NULL,
  real_land = NULL,
  mask_val = NULL
)
```

## Arguments

- x:

  SpatRaster

- n:

  Number of classes

- weighting:

  Vector of finite, non-negative weights with a positive sum.

- level_names:

  Character vector of labels indexed by class code.

- real_land:

  SpatRaster with real landscape (see details)

- mask_val:

  Value to mask (refers to real_land). When masking, `x` and `real_land`
  must have matching geometry.

## Value

SpatRaster

## Details

Mode 1: Calculate the optimum breakpoints using Jenks natural breaks
optimization, the number of classes is determined with \`n\`. The Jenks
optimization seeks to minimize the variance within categories, while
maximizing the variance between categories.

Mode 2: Class codes correspond to positions in the weighting vector.
Classes with zero weight are skipped. Use `level_names` to give the
classes text labels. Weights are divided by their sum to get class
proportions.

Mode 3: For a given 'real' landscape the number of classes and the
weightings are extracted and used to classify the given landscape (any
given weighting parameter is overwritten in this case!). If an optional
mask value is given the corresponding class from the 'real' landscape is
cut from the landscape beforehand.

Missing values are preserved. Tied values remain in the same class, so
the result can contain fewer classes than requested.

## Examples

``` r
fractal_landscape <- nlm_fbm(20, 20, user_seed = 1)
gradient_landscape <- nlm_planargradient(20, 20, direction = 90)

# Mode 1
landscape_classify(fractal_landscape,
                   n = 3,
                   level_names = c("Land Use 1", "Land Use 2", "Land Use 3"))
#> class       : SpatRaster
#> size        : 20, 20, 1  (nrow, ncol, nlyr)
#> resolution  : 1, 1  (x, y)
#> extent      : 0, 20, 0, 20  (xmin, xmax, ymin, ymax)
#> coord. ref. : Cartesian (Meter)
#> source(s)   : memory
#> categories  : layer
#> name        :      layer
#> min value   : Land Use 1
#> max value   : Land Use 3

# Mode 2
landscape_classify(fractal_landscape,
                   weighting = c(0.5, 0.25, 0.25),
                   level_names = c("Land Use 1", "Land Use 2", "Land Use 3"))
#> class       : SpatRaster
#> size        : 20, 20, 1  (nrow, ncol, nlyr)
#> resolution  : 1, 1  (x, y)
#> extent      : 0, 20, 0, 20  (xmin, xmax, ymin, ymax)
#> coord. ref. : Cartesian (Meter)
#> source(s)   : memory
#> categories  : layer
#> name        :      layer
#> min value   : Land Use 1
#> max value   : Land Use 3

# Mode 3
real_land <- landscape_classify(gradient_landscape,
                                n = 3,
                                level_names = c("Land Use 1", "Land Use 2", "Land Use 3"))

fractal_landscape_real <- landscape_classify(fractal_landscape, real_land = real_land)
fractal_landscape_mask <- landscape_classify(fractal_landscape, real_land = real_land, mask_val = 1)

if (FALSE) { # \dontrun{
landscapes <- c(fractal_landscape, real_land, fractal_landscape_real,
                fractal_landscape_mask)
names(landscapes) <- c("NLM", "Reference", "Classified", "Masked")
terra::plot(landscapes)
} # }
```
