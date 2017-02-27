The &lt;linearsolver&gt; context
==========================
The &lt;linearsolver&gt; context is used to define everything related to linear solvers.

-   Attributes:
` class - Set the class of linear solver (dense, spr, samg, superlu, petsc).`

Most of the tags beneath are only used with a PETSc based solver.

&lt;type&gt;
------

Use this to define the linear solver to be used.

-   Attributes: None
-   Value: The type of linear solver. See the [PETSc](http://www.mcs.anl.gov/petsc/documentation/linearsolvertable.html) list.

Example:
``` xml
<type>gmres</type>
```

&lt;pc&gt;
----

Use this to define the preconditioner to be used.

-   Attributes: None
-   Value: The type of preconditioner. See the [PETSc](http://www.mcs.anl.gov/petsc/documentation/linearsolvertable.html) list. Additionally, you can specify "ASMLU" to use additive Schwarz with exact local solvers.

Example:
``` xml
<pc>asm</pc>
```

&lt;nx&gt; and &lt;ny&gt;
-------------

The "asmlu" and "asm" preconditioners operate on subdomains. If nothing is specified, one subdomain per patch is used in serial, and one subdomain per MPI node in parallel. You can override this using these tags. For instance,

``` xml
  <nx>1</nx>
  <ny>1</ny>
```

would yield one subdomain per patch, while

``` xml
  <nx>2</nx>
  <ny>2</ny>
```

would yield 4 subdomains per patch. There is currently no way to have a subdomain consisting of a given number of patches.

&lt;ncomponents&gt;
-------------

When using the 'fieldsplit' preconditioner (Schur block preconditioner for Navier-Stokes solvers), you can use the <ncomponents> tag to set the number of velocity / pressure components.

``` xml
  <ncomponents>2 1</ncomponents>
```

&lt;atol&gt;
------
Use this to specify the absolute tolerance for iterative solvers.

-   Attributes: None
-   Value: The tolerance

Example:
``` xml
<atol>1.0e-10</atol>
```

&lt;rtol&gt;
------
Use this to specify the relative tolerance for iterative solvers.

-   Attributes: None
-   Value: The tolerance

Example:

``` xml
<rtol>1.0e-10</rtol>
```

&lt;dtol&gt;
------
Use this to specify the divergence tolerance for iterative solvers (how much the residual can grow before process is assumed diverged).

-   Attributes: None
-   Value: The tolerance

Example:
``` xml
<dtol>1.0e3</dtol>
```

&lt;maxits&gt;
--------
Use this to specify the maximum number of iterations for iterative solvers.

-   Attributes: None
-   Value: The maximum number of iterations

Example:
``` xml
<maxits>1000</maxits>
```

&lt;nullspace&gt;
-----------
Use this if your operator has a null space.

-   Attributes: None
-   Value: The type of null space (currently only constant is allowed).

Example:
``` xml
<nullspace>constant</nullspace>
```

&lt;package&gt;
---------
Use this if you want to use an external solver/preconditioner through PETSc, see the [PETSc documentation](http://www.mcs.anl.gov/petsc/documentation/index.html).

-   Attributes: None
-   Value: The name of the package.

Example:
``` xml
<package>petsc</package>
```

&lt;levels&gt;
--------
Use this to control the number of levels in a multi-level preconditioner such as AMG.

-   Attributes: None
-   Value: The number of levels

Example:
``` xml
<levels>2</levels>
```

&lt;overlap&gt;
---------
Use this to control the overlap in an additive Schwarz preconditioner.

-   Attributes: None
-   Value: The number of levels

Example:
``` xml
<levels>2</levels>
```

&lt;hypretype&gt;
-----------
Use this to set the type of preconditioner if you are using one from the HYPRE package.

-   Attributes: None
-   Value: The name of the HYPRE preconditioner (pilut, parasails, boomeramg, euclid)

Example:
``` xml
<hypretype>parasails</hypretype>
```

&lt;dirsmoother&gt;
-------------
Use this to define a direction smoother for a multigrid method. These are poor man's line smoothers. Reorder the DOFs to let the stretched direction run first. NOTE: You have to have a natural ordering of the DOFs for this to work.

-   Attributes:
` block - The block to apply the smoother to - needed if combined with fieldsplit.`
`  type  - Smoothing to apply. Typically 'asm'`
`  order - Reordering of DOFs`
`* Value: None`

Example:
``` xml
  <dirsmoother block="2" type="asm" order="213"/>
```