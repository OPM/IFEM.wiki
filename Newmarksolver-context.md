The **&lt;newmarksolver&gt;** context is used for everything related to the incremental solution of a dynamic systems of equations, based on Newmark time integration formulas.

Attributes:
- _alpha_ - The Hilber-Hughes-Taylor alpha-parameter, &alpha;<sub>H</sub>
- _alpha1_ - The mass-proportional damping factor, &alpha;<sub>1</sub>
- _alpha2_ - The stiffness-proportional damping factor, &alpha;<sub>2</sub>.
             If negative, it applies on material the stiffness only for nonlinear problems.
- _beta_ - The Newmark parameter &beta;. Default: &beta;=0.25(1-&alpha;<sub>H</sub>)<sup>2</sup>.
- _gamma_ - The Newmark parameter &gamma;. Default: &gamma;=0.5-&alpha;<sub>H</sub>.
- _rho_inf_ - The spectral radius at infinity, &rho;<sub>&infin;</sub>

If &rho;<sub>&infin;</sub> is defined and not &alpha;<sub>H</sub>, then
&alpha;<sub>H</sub> = (&rho;<sub>&infin;</sub>-1)/(&rho;<sub>&infin;</sub>+1).

The **&lt;newmarksolver&gt;** context can have the following sub-contexts:

### &lt;timestepping&gt;
Use this to control everything related to the time stepping itself.
See the [Timestepping context](Timestepping-context "wikilink") page.

### &lt;maxits&gt;
Use this to control the maximum number of Newton-Raphson iterations in a time step.

Attributes: None

Value: The maximum number of iterations

Example:
``` xml
<maxits>10</maxits>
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

### &lt;referenceNorm&gt;
Use this to specify how the reference norm used in the convergence check should be updated.

Attributed: None

Value: MAX (default) or ALL. If ALL, always use the energy norm of iteration 0 as reference in the subsequent iterations of that time step. If MAX, use the highest energy norm of the zero'th iteration detected so far, as reference norm in the next time step.

### &lt;predictor&gt;
Use this to control the type of predictor to use.

Attributes: None

Value: Either "constant displacement", "constant velocity", or "zero acceleration".

Example:
``` xml
<predictor>constant displacement</predictor>
```
