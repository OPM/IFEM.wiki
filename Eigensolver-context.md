The **&lt;eigensolver&gt;** context is used to control everything related to eigenvalue solvers.

Attributes:
- _mode_ - Controls which ARPACK method to use (integer in range [1,6]).
  See the [&lt;mode&gt;](#mode) tag below.

**Example:**
```xml
<eigensolver mode="3">
  <nev>3</nev>
  <ncv>4</ncv>
  <shift>1.0e3</shift>
</eigensolver>
```

The **&lt;eigensolver&gt;** context can have the following sub-contexts.

### &lt;mode&gt;

Use this to control which ARPACK method to use.
- Attributes: None
- Value: The method to use, integer in range [1,6].

Example:
``` xml
<mode>3</mode>
```

The value of the &lt;mode&gt; context has the following interpretation:
- 1 : Standard eigenvalue problem in regular mode
- 2 : Standard eigenvalue problem in shift-invert mode
- 3 : Generalized eigenvalue problem in inverse mode
- 4 : Generalized eigenvalue problem in shift-invert mode
- 5 : Generalized eigenvalue problem in buckling mode
- 5 : Generalized eigenvalue problem in Cayley mode

Mode 4 is typically used fro free vibration analsysis and mode 5 is for
linearized buckling analysis.
Refer to the [ARPACK documentation](https://epubs.siam.org/doi/book/10.1137/1.9780898719628) for details on the different methods, or browse the
[ARPACK github repository](https://github.com/opencollab/arpack-ng).

### &lt;nev&gt;

Use this to set the number of eigenvalues to compute.

- Attributes: None
- Value: The number of eigenvalues

Example:

``` xml
<nev>3</nev>
```

### &lt;ncv&gt;

Use this to set the number of Arnoldi vectors to compute.

- Attributes: None
- Value: The number of Arnoldi vectors

Example:
``` xml
<ncv>4</ncv>
```

### &lt;shift&gt;

Use this to control the eigenvalue shift (used to avoid numerical issues).

- Attributes: None
- Value: The eigenvalue shift

Example:
``` xml
<shift>1.0e3</shift>
```
