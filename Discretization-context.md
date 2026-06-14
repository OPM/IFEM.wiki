The **&lt;discretization&gt;** context is used for parameters related to the geometry discretization.

**Example:**
``` xml
  <discretization type="lrsplines">
    <nGauss>3 4</nGauss>
  </discretization>
```

Attributes:
- _type_ - The type of discretization to use.
  It can be one of `lagrange`, `spectral`, `splines` (the default), `lrsplines` or `triangular`.

The following sub-context can be used.

### &lt;nGauss&gt;

Use this to set the number of Gaussian quadrature points to use.

Attributes: None

Value: The number of quadrature points to use over each element (or knot-span) in each parametric direction.

One or two (space-separated) values can be specified.
If specified, the second value applies to the global L2-projection and norm integration and the first value applies to the tangent integration (and associated residual) only.

Example:
``` xml
<nGauss>3 4</nGauss>
```
