The &lt;eigensolver&gt; context
=========================

The &lt;eigensolver&gt; context is used to control everything related to eigenvalue solvers.

&lt;mode&gt;
------

Use this to control which ARPACK method to use.
-   Attributes: None
-   Value: The method to use, see the [ARPACK documentation](http://www.caam.rice.edu/software/ARPACK/UG/node98.html#SECTION001023000000000000000).

Example:
``` xml
<mode>3</mode>
```

&lt;nev&gt;
-----
Use this to set the number of eigenvalue to compute.

-   Attributes: None
-   Value: The number of eigenvalues

Example:

``` xml
<nev>3</nev>
```

&lt;ncv&gt;
-----
Use this to set the number of Arnoldi vectors to compute.

-   Attributes: None
-   Value: The number of Arnoldi vectors

Example:
``` xml
<ncv>4</ncv>
```

&lt;shift&gt;
-------
Use this to control the eigenvalue shift (used to avoid numerical issues).

-   Attributes: None
-   Value: The eigenvalue shift

Example:
``` xml
<shift>1.0e3</shift>
```