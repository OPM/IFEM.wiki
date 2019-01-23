## The _adaptive_ context

The &lt;adaptive&gt; context is used for everything related to adaptive simulations.

**Example:**
``` xml
  <adaptive>
    <maxstep>3</maxstep>
    <beta type="truebeta">7</beta>
    <maxdof>10000</maxdof>
    <errtol>0.000001</errtol>
    <knot_mult>1</knot_mult>
    <scheme>isotropic_function</scheme>
    <use_norm>1</use_norm>
    <use_sub_norm>1</use_sub_norm>
    <store_eps_mesh/>
    <test_linear_independence/>
  </adaptive>
```

### maxstep
Termination criterium. The maximum number of adaptive steps to perform.
-   Attributes: None
-   Value: The maximum number of steps to perform

Example:
``` xml
<maxstep>10</maxstep>
```

### maxdof
Termination criterium. The maximum number of degrees of freedom to allow in model.
-   Attributes: None
-   Value: The number of degrees of freedom

Example:
``` xml
<maxdof>10000</maxdof>
```

### errtol
Termination criterium. The error tolerance used (when analytic solution is available). Measured in percentage.
-   Attributes: None
-   Value: The error tolerance

Example:
``` xml
<errtol>0.00001</errtol>
```

### beta
How many elements shall be refined in each iteration. Measured in percentage. There are 3 variations on this:
-   **Elements**: (Default) Tags the beta percent elements with largest error and refines these as according to the selected scheme.
-   **Threshold**: Tags all elements with error larger than beta times max{err} and refines these according to the selected scheme (beta < 100).
-   **Maximum**: Identical to the above
-   **Average**: Tags all elements with error larger than beta times avg{err} and refines these according to the selected scheme.
-   **Minimum**: Tags all elements with error larger than beta times min{err} and refines these according to the selected scheme (beta > 100).
-   **TrueBeta**: The growth rate of the number of basis functions in the solution space measured in percentage. I.e. if you have n DOF's at iteration i, you will have (at least) n(1+beta/100) functions at iteration i+1. Note that beta is not the number of elements to be refined as this makes convergence plots impossible to compare since the ratio between DOF's and elements is very dependent on the refinement scheme and knot multiplicity.
-   **Symmetrized**: Same as none except symmetry is attempted enforced by selecting all functions that has the same error as the last function that was initially selected.
-   Attributes: Type (truebeta, threshold, maximum, average, minimum or none)
-   Value: The percentage

Example:
``` xml
<beta>10</beta>
<beta type="truebeta">10</beta>
<beta type="threshold">50</beta>
<beta type="average">100</beta>
<beta type="minimum">200</beta>
```

### knot_mult
Knot multiplicity. All inserted meshlines will have this multiplicity. The continuity across meshlines is given as <img src="http://mathurl.com/hr3d6ot.png" width="48">, where p is the polynomial degree of the spline and m is the multiplicity of the line
-   Attributes: None
-   Value: The meshline multiplicity

Example:
``` xml
<knot_mult>1</knot_mult>
```

### store_eps_mesh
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

### test_linear_independence
Check that the obtained LR spline space satisifies the linear independence requirement. This is done through rational integer arithmetics and a dense matrix of size DOF x N, where N is the number of basis function in the tensor product expansion of the LR spline. **Warning**: Costly operation, and high memory consumption (max 3000-4000 DOF using 4GB RAM machines)!
-   Attributes: None
-   Value: None

Example:
``` xml
<test_linear_independence/>
```

### scheme
The refinement scheme to use. Fullspan will refine all functions with support on an element, minspan will refine only one, and isotropic_function will ensure isotropic elements by refining a net for each refined basis function. Complete description of the schemes in LR paper.
Postprocessing of mesh is available in three variations. Setting the maximum number of T-joints (or hanging nodes) on each element. Meshlines will be extended until all elements satisfy this. Max aspect ratio is defined as the ratio of the height to width of each element (as measured in the parametric space!). Gaps are defined as an element with a T-joint on each side but lacking the meshline connecting these.
-   Attributes: maxAspectRatio, maxTjoints, closeGaps
-   Value: The scheme (fullspan, minspan, isotropic_function)

|<img src="https://github.com/OPM/IFEM/wiki/refinement-strategies-fullspan.png" width="300px"> | <img src="https://github.com/OPM/IFEM/wiki/refinement-strategies-minspan.png" width="300px"> | <img src="https://github.com/OPM/IFEM/wiki/refinement-strategies-structuredmesh.png" width="300px"> |
| :---: | :---: | :---: |
| **Fullspan** | **Minspan** | **isotropic_function** |

Example:
``` xml
<scheme>fullspan</scheme>
<scheme maxAspectRatio="2.0" maxTjoints="1" closeGaps="True" value="minspan"/>
<scheme maxTjoints="1" closeGaps="True" value="isotropic_function"/>
```

### use_norm
Index of the element norm to use for refinement. Value 0 will use analytic solution (if present) and any other value, will use the projection technique listed in the postprocessing tag.
-   Attributes: None
-   Value: The index of the element norm to use.

Example:
``` xml
<use_norm>?</use_norm>
```

### use_sub_norm
Index of the element sub norm to use for refinement.
-   Attributes: None
-   Value: The index of the element subnorm to use.

Example:
``` xml
<use_sub_norm>?</use_sub_norm>
```
