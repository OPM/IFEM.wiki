The _eigensolver_ context
=========================

The &lt;eigensolver&gt; context is used to control everything related to eigenvalue solvers.

**Example:**
```xml
<eigensolver>
  <mode>3</mode>
  <nev>3</nev>
  <ncv>4</ncv>
  <shift>1.0e3</shift>
</eigensolver>
```

### mode
Use this to control which ARPACK method to use.
-   Attributes: None
-   Value: The method to use, see the [ARPACK documentation](http://www.caam.rice.edu/software/ARPACK/UG/node98.html#SECTION001023000000000000000).

Example:
``` xml
<mode>3</mode>
```

### nev
Use this to set the number of eigenvalue to compute.

-   Attributes: None
-   Value: The number of eigenvalues

Example:

``` xml
<nev>3</nev>
```

### ncv
Use this to set the number of Arnoldi vectors to compute.

-   Attributes: None
-   Value: The number of Arnoldi vectors

Example:
``` xml
<ncv>4</ncv>
```

### shift
Use this to control the eigenvalue shift (used to avoid numerical issues).

-   Attributes: None
-   Value: The eigenvalue shift

Example:
``` xml
<shift>1.0e3</shift>
```