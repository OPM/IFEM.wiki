The **&lt;nonlinearsolver&gt;** context is used for everything related to the incremental solution of a nonlinear systems of equations. It can have the following sub-contexts:

### &lt;timestepping&gt;
Use this to control everything related to (pseudo-)time stepping.
See the [Timestepping context](Timestepping-context "wikilink") page.

### &lt;maxits&gt;
Use this to control the maximum number of Newton-Raphson iterations in a time step.

Attributes: None

Value: The maximum number of iterations

Example:
``` xml
<maxits>10</maxits>
```

### &lt;nupdate&gt;
Use this to control the number of iterations with recalculation of tangent matrices (modified Newton-Raphson).

Attributes: None

Value: The number of iterations.

Example:
``` xml
<nupdate>2</nupdate>
```

### &lt;rtol&gt;
Use this to control the convergence tolerance.

Attributes: None

Value: The convergence tolerance, &epsilon;<sub>tol</sub> (default 1.0e-6)

The nonlinear iterations are converged when &delta;<i>E</i> = &delta;<b>u</b><b>R</b> &lt; &epsilon;<sub>tol</sub> <i>E</i><sub>ref</sub> where &delta;<b>u</b> denotes the iterative solution vector, <b>R</b> is the associated force residual, and <i>E</i><sub>ref</sub> is the reference energy norm, typically &delta;<i>E</i> evaluated in iteration 0 of the time step in question.

Example:
``` xml
<rtol>1.0e-6</rtol>
```

### &lt;dtol&gt;
Use this to control the divergence tolerance.

Attributes: None

Value: The divergence tolerance, &epsilon;<sub>div</sub> (default 10.0)

The nonlinear iterations have diverged if &delta;<i>E</i> &gt; &epsilon;<sub>div</sub><i>E</i><sub>ref</sub> or if &delta;<i>E</i> is increasing in three consecutive iterations. Iteration cut-back is then performed (if possible), or the simulation is terminated.

Example:
``` xml
<dtol>1.0e3</dtol>
```

### &lt;eta&gt;
Use this to control the line search tolerance (when to switch to a simple line search).

Attributes: None

Value: The line search tolerance, &eta;.

Example:
``` xml
<eta>1.0e-3</eta>
```

### &lt;printSlow&gt;
Use this to print out the worst DOFs, i.e., the DOFs with the largest contribution to the convergence norm, in case slow convergence is detected.

Attributes: None

Value: Number of DOFs to print out (default 0, i.e., no print)

This option can be useful as a model debugging tool, to help pinpoint problem regions in numerically unstable models. The DOFs are identified with the global node number and the local DOF withing that node. The DOF type is also printed if the model contains DOFs of different types.

Example:
```xml
<printSlow>5</printSlow>
```

### &lt;referenceNorm&gt;
Use this to specify how the reference norm used in the convergence check should be updated.

Attributed: None

Value: MAX (default) or ALL. If ALL, always use the energy norm of iteration 0 as reference in the subsequent iterations of that time step. If MAX, use the highest energy norm of the zero'th iteration detected so far, as reference norm in the next time step.
