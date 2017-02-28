The &lt;geometry&gt; context
======================

The geometry context is for everything related to geometry definitions.

&lt;patchfile&gt;
-----------

Use this to load a geometry from a .g2 file.

-   Attributes: None
-   Value: The g2 file

Example:
``` xml
  <patchfile>foo.g2</patchfile>
```

&lt;nodefile&gt;
----------
Use this to load node numbering from a .gno file. **Note: this is deprecated.**

-   Attributes: None
-   Value: The gno file

Example:
``` xml
<nodefile>foo.gno</nodefile>
```

&lt;partitioning&gt;
--------------
Use this to partition your geometry for parallel computations.

-   Attributes:
` - procs - The number of processors this partitioning is valid for`
-   Value: One or more more <part> tags.
` - A `<part>` tag is of the format`
``` xml
     <part proc="x" lower="y" upper="z"/>

```

Here x is the processor number (zero indexed), y is the lower patch (one indexed) and z is the upper patch (on indexed).

Example:

``` xml
<partitioning procs="2">
  <part proc="0" lower="1" upper="3"/>
  <part proc="1" lower="4" upper="5"/>
</partitioning>
```

You can have several partitionings defined in your input file, the appropriate one will be chosen on runtime.

&lt;refine&gt;
--------
Use this to refine your geometry definition (knot insertion, or h-refinement).

-   Attributes:

` - patch - Use this to refine a particular patch`
` - lowerpatch - The lower patch number`
` - upperpatch - The upper patch number`
` - u, v, w - The number of knot-insertions to do for each existing knot-span in the given direction (uniform refinement)`
` - dir - The direction to refine in. Used with nonuniform refinements (one indexed)`
-   Value: If empty, uniform refinement is assumed. Otherwise it contains either the explicit relative knot positions (in range \[0.0,1.0\]), or specification of a graded or biased refinement (see examples below).

Example:
``` xml
  <refine lowerpatch="1" upperpatch="3" u="1" v="2" w="3"/>
  <refine patch="4" dir="1">0.01 0.05 0.10 0.5 0.7</refine>
  <refine patch="4" dir="2">graded 5 1.2 0.0 0.6</refine>
  <refine patch="5" dir="1">biased 5 3.0 0.1 0.6</refine>
```

In the third example containing the keyword "graded" (or just "g"), the first numerical value is the number of knot-insertions (for each existing knot-span) and the second value (\(\alpha\)) is the relative size of two neighboring knot-spans, i.e. \(du_{i+1} = \alpha du_i, i=1 \ldots n-1\). The two last values are optional start and stop parameters (relative, in range \[0.0,1.0\]) for the graded refinement. Their default values are 0.0 and 1.0, respectively which implies the entire knot-span.

In the fourth example containing the keyword "biased" (or just "b"), "), the first numerical value is the number of knot-insertions (for each existing knot-span) and the second value (\\alpha) is the bias ratio, i.e., the ratio of the last knot-span to the first knot-span; \(du_n = \alpha du_1\). The two last values are optional start and stop parameters (relative, in range \[0.0,1.0\]) for the biased refinement. Their default values are 0.0 and 1.0, respectively which implies the entire knot-span.

&lt;raiseorder&gt;
------------

Use this to raise the order of your geometry definition (order elevation, or p-refinement).

-   Attributes:

` - patch - Use this to order elevate a particular patch`
` - lowerpatch - The lower patch number`
` - upperpatch - The upper patch number`
` - u, v, w - The number of orders to raise in for the given direction.`

Example:
``` xml
<raiseorder lowerpatch="1" upperpatch="3" u="1" v="2" w="3"/>
```

&lt;topologysets&gt;
--------------
Use this to group topological entities. Used for applying boundary conditions, etc.

-   Attributes: None
-   Value: One or more <set> tags.

` `<set>` tag`
`    Attributes:`
`     - name - The name of the topology set`
`     - type - The type of the topological entities in this group (face, edge, vertex)`
`     - closure - Whether or not to include end points (closed, open).`
`    Value: One or more `<item>` tags`
`      `<item>` tag`
`        Attributes:`
`          patch - The patch this entity exists on`
`        Value:`
`          Space separated list of entities (one indexed).`

Example:
``` xml
<topologysets>
  <set name="Homogenous" type="edge">
    <item patch="1">4</item>
  </set>
  <set name="Neumann" type="face">
    <item patch="1">1 2 3</item>
  </set>
  <set name="fixpoint" type="vertex">
    <item patch="1">1 2 3</item>
  </set>
</topologysets>
```

The convention for the topology entities in 2D: ![The 2D topology entities](https://github.com/akva2/IFEM/raw/wiki/doc/wiki/2D-entities.png)

The convention for the topology entities in 3D: ![The 3D topology entities](https://github.com/akva2/IFEM/raw/wiki/doc/wiki/3D-entities.png)
