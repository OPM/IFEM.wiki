The **&lt;linearsolver&gt;** context is used to define everything related to the linear equation solvers.

Attributes:
- _class_ - Set the class of linear solver.
   It can either be one of `dense`, `superlu` (the default), `spr`, `samg` or `petsc`.
- _l2class_ - Set the class of linear solver used for global L2-projection methods (see the [&lt;projection&gt;](Postprocessing-context#projection) context.
   It can either be `superlu` (the default) or `petsc`.
- _fixZeros_ - `true` or `false` (default).
   If [element activation](Geometry-context#activation) is used, setting this
   to `true` will constrain all DOFs only connected to elements not activated
   yet to zero, to avoid that the linear equation system becomes singular.

The **&lt;linearsolver&gt;** context can have the following sub-contexts.
They are used only with a PETSc-based solver (i.e., when `class=petsc`).

### &lt;type&gt;

Use this to specify which linear solver in PETSc to use.

- Attributes: None
- Value: The type of linear solver.
  See the [PETSc](https://petsc.org/release/overview/linear_solve_table) list.

Example:
``` xml
<type>gmres</type>
```

### &lt;pc&gt;

Use this to define the preconditioner to be used.

- Attributes: None
- Value: The type of preconditioner.
  See the [PETSc](https://petsc.org/release/overview/linear_solve_table) list.
  Additionally, you can specify `ASMLU` to use additive Schwarz with exact local solvers.

Example:
``` xml
<pc>asm</pc>
```

### &lt;gmres_restart_iterations&gt;

Use this to set the number of Arnoldi iterations before restart in the GMRES method.

Example:
```xml
<gmres_restart_iterations>50</gmres_restart_iterations>
```

### &lt;asm&gt;

The `asmlu` and `asm` preconditioners operate on subdomains.
If nothing is specified, one subdomain per patch is used in serial, and one subdomain per MPI node in parallel.
You can override this using these tags. For instance,

```xml
<asm nx="1" ny="1"/>
```
would yield one subdomain per patch, while
``` xml
<asm nx="2" ny="2"/>
```

would yield 4 subdomains per process.
There is currently no way to have a subdomain consisting of a given number of patches.

### &lt;atol&gt;

Use this to specify the absolute tolerance for iterative solvers.

- Attributes: None
- Value: The tolerance

Example:
``` xml
<atol>1.0e-10</atol>
```

### &lt;rtol&gt;

Use this to specify the relative tolerance for iterative solvers.

- Attributes: None
- Value: The tolerance

Example:

``` xml
<rtol>1.0e-10</rtol>
```

### &lt;dtol&gt;

Use this to specify the divergence tolerance for iterative solvers (how much the residual can grow before process is assumed diverged).

- Attributes: None
- Value: The tolerance

Example:
``` xml
<dtol>1.0e3</dtol>
```

### &lt;maxits&gt;

Use this to specify the maximum number of iterations for iterative solvers.

- Attributes: None
- Value: The maximum number of iterations

Example:
``` xml
<maxits>1000</maxits>
```

### &lt;nullspace&gt;

Use this if your operator has a null space.

- Attributes: None
- Value: The type of null space (currently only constant is allowed)

Example:
``` xml
<nullspace>constant</nullspace>
```

### &lt;package&gt;

Use this if you want to use an external solver/preconditioner through PETSc, see the [PETSc documentation](https://petsc.org/release/).

- Attributes: None
- Value: The name of the package

Example:
``` xml
<package>petsc</package>
```

### &lt;hypre&gt;

Use this to control parameters for the preconditioner if you are using one from the HYPRE package.

- Attributes: None
- Value: The name of the HYPRE preconditioner (`pilut`, `parasails`, `boomeramg`, `euclid` )

Example:
``` xml
<hypre type="parasails"/>
```

### &lt;multigrid&gt;

Use this to control parameters for multigrid preconditioners.

- Attributes: `smoother`, `levels`, `no_smooth`, `no_fine_smooth`, `finesmoother`, `ksp`, `coarse_solver`, `max_coarse_size`
- Value: None

Example:
```xml
<multigrid smoother="sor" levels="4" finesmoother="asm" ksp="richardson"/>
```

### &lt;block&gt;

Use this to define blocks for schur-type field-split preconditioner (currently only two fields).

- Attributes:
  - _basis_ - Bases block consists of. String with 1,2,3
  - _components_ - Components from given basis block consists of
- Values: Any of the sub-contexts listed above.

A block either consists of a given number of bases, or a given number of components for a single given basis.
All relevant tags can then be specified for the block using the xml hierarchy.

To have two blocks, one for each basis, using a SOR preconditioner for the first block
and a multigrid for the second block (i.e., a mixed saddle-point problem like Stokes), you would use

```xml
<block basis="1">
  <pc>sor</pc>
</block>
<block basis="2">
  <pc>gamg</pc>
  <multigrid smoother="sor" no_smooth="4"/>
</block>
```

Likewise, to have two blocks, one for velocity and one for pressure, using a SOR preconditioner for the first block
and an asm preconditioner for the second block (ie a equal-order saddle-point problem like Stokes), you would use

```xml
<block basis="1" components="123">
  <pc>sor</pc>
</block>
<block basis="1" components="4">
  <pc>gamg</pc>
  <multigrid smoother="sor" no_smooth="4"/>
</block>
```

### &lt;schur&gt;

Use this to set the type of the field split/schur complement preconditioner used with multiple blocks.

- Attributes: None
- Value: `upper`, `lower`, `diagonal`

Example:
```xml
<schur>upper</schur>
```
