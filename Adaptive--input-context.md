The &lt;adaptive&gt; context
======================

The &lt;adaptive&gt; context is used for everything related to adaptive simulations.

&lt;maxstep&gt;
---------
Termination criterium. The maximum number of adaptive steps to perform.
-   Attributes: None
-   Value: The maximum number of steps to perform

Example:
``` xml
<maxstep>10</maxstep>
```

&lt;maxdof&gt;
--------
Termination criterium. The maximum number of degrees of freedom to allow in model.
-   Attributes: None
-   Value: The number of degrees of freedom

Example:
``` xml
<maxdof>10000</maxdof>
```

&lt;errtol&gt;
--------
Termination criterium. The error tolerance used (when analytic solution is available). Measured in percentage.
-   Attributes: None
-   Value: The error tolerance

Example:
``` xml
<errtol>0.00001</errtol>
```

&lt;beta&gt;
------
How many elements shall be refined in each iteration. Measured in percentage. There are 3 variations on this:
-   **Elements**: Tags the beta percent elements with largest error and refines these as according to the selected scheme.
-   **Threashold**: Tags all elements with error larger than beta\*max{err} and refines these according to the selected scheme.
-   **TrueBeta**: The growth rate of the number of basis functions in the solution space measured in percentage. I.e. if you have n DOF's at iteration i, you will have (at least) n\*(1+beta/100) functions at iteration i+1. Note that beta is not the number of elements to be refined as this makes convergence plots impossible to compare since the ratio between DOF's and elements is very dependent on the refinement scheme and knot multiplicity.
-   Attributes: Type (truebeta, threashold or none)
-   Value: The percentage

Example:
``` xml
<beta>10</beta>
<beta type="truebeta">10</beta>
<beta type="threashold">50</beta>
```
&lt;symmetry&gt;
----------
For symmetric problems, i.e. when we expect the mesh to be symmetric. The refinement scheme will always refine a number of elements which is a multiple of the symmetry-value.

**This is deprecated**. It is possible to set the value, but it is not used for anything.

-   Attributes: None
-   Value: The number symmetry axes.

Example:
``` xml
<symmetry>2</symmetry>
```

&lt;knot_mult&gt;
-----------
Knot multiplicity. All inserted meshlines will have this multiplicity. The continuity across meshlines is given as C^{p-m}, where p is the polynomial degree of the spline and m is the multiplicity of the line
-   Attributes: None
-   Value: The meshline multiplicity

Example:
``` xml
<knot_mult>1</knot_mult>
```

&lt;store_eps_mesh&gt;
----------------
Output the mesh to a EPS file for inspection or publication. Stores 4 files for each iteration

-   param_mesh_XXX.eps - all meshlines (elements) in the parametric space
-   physical_mesh_XXX.eps - all meshlines (elements) mapped to the physical space
-   param_dot_mesh_XXX.eps - meshlines in parametric space, and each basis function marked with a yellow dot at its greville point
-   physical_dot_mesh_XXX.eps - meshlines in physical space and each control point marked with a grey dot at its coordinates.
where XXX is the iteration step.
-   Attributes: None
-   Value: None

Example:
``` xml
<store_eps_mesh/>
```
&lt;test_linear_independence&gt;
--------------------------
Check that the obtained LR spline space satisifies the linear independence requirement. This is done through rational integer arithmetics and a dense matrix of size DOF x N, where N is the number of basis function in the tensor product expansion of the LR spline. **Warning**: Costly operation, and high memory consumption (max 3000-4000 DOF using 4GB RAM machines)!
-   Attributes: None
-   Value: None

Example:
``` xml
<test_linear_independence/>
```

&lt;scheme&gt;
--------
The refinement scheme to use. Fullspan will refine all functions with support on an element, minspan will refine only one, and isotropic_function will ensure isotropic elements by refining a net for each refined basis function. Complete description of the schemes in LR paper.
Postprocessing of mesh is available in three variations. Setting the maximum number of T-joints (or hanging nodes) on each element. Meshlines will be extended until all elements satisfy this. Max aspect ratio is defined as the ratio of the height to width of each element (as measured in the parametric space!). Gaps are defined as an element with a T-joint on each side but lacking the meshline connecting these.
-   Attributes: maxAspectRatio, maxTjoints, closeGaps
-   Value: The scheme (fullspan, minspan, isotropic_function)

Example:
``` xml
<scheme>fullspan</scheme>
<scheme maxAspectRatio="2.0" maxTjoints="1" closeGaps="True" value="minspan"/>
<scheme maxTjoints="1" closeGaps="True" value="isotropic_function"/>
```

&lt;use_norm&gt;
----------
Index of the element norm to use for refinement. Value 0 will use analytic solution (if present) and any other value, will use the projection technique listed in the postprocessing tag.
-   Attributes: None
-   Value: The index of the element norm to use.

Example:
``` xml
<use_norm>?</use_norm>