### The IFEM input format

The input format in IFEM is xml based. If you do not know the general anatomy of an XML file, we suggest you go [read](http://www.w3schools.com/xml/xml_whatis.asp) about it.

### IFEM conventions
In general, an XML tag is of the format
``` xml
  <tag attribute="something">somevalue</tag>
```
For convenience, you can also use
``` xml
  <tag attribute="something" value="somevalue"/>
```
in IFEM.

Anatomy of an input file
------------------------

The general format of an input file is

``` xml
<simulation>
  <settingcontext1>
    <setting1/>
    <setting2/>
  </settingcontext1>
  <settingcontext2>
    <setting1/>
    <setting2/>
  </settingcontext2>
</simulation>
```

The "simulation" tag is the root tag and shall always be present. Additionally, all contexts can be used in an application-specific super-context. The settings will then only be applied to the particular (sub)-solver.

### Available contexts
-   [The &lt;adaptive&gt; context](/IFEM_settings_adaptive "wikilink")
-   [The &lt;boundaryconditions&gt; context](/IFEM_settings_bc "wikilink")
-   [The &lt;discretization&gt; context](/IFEM_settings_discretization "wikilink")
-   [The &lt;eigensolver&gt; context](/IFEM_settings_eigen_solver "wikilink")
-   [The &lt;geometry&gt; context](/IFEM_settings_geometry "wikilink")
-   [The &lt;linearsolver&gt; context](/IFEM_settings_linear_solver "wikilink")
-   [The &lt;nonlinearsolver&gt; context](/IFEM_settings_nonlinear_solver "wikilink")
-   [The &lt;postprocessing&gt; context](/IFEM_settings_postprocessing "wikilink")
