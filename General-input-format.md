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
- [The &lt;adaptive&gt; context](https://github.com/akva2/IFEM/wiki/Adaptive--input-context)
- [The &lt;boundaryconditions&gt; context](https://github.com/akva2/IFEM/wiki/Boundaryconditions-context)
- [The &lt;discretization&gt; context](https://github.com/akva2/IFEM/wiki/Discretization-context)
- [The &lt;eigensolver&gt; context](https://github.com/akva2/IFEM/wiki/Eigensolver-context)
- [The &lt;geometry&gt; context](https://github.com/akva2/IFEM/wiki/Geometry-context)
- [The &lt;linearsolver&gt; context](https://github.com/akva2/IFEM/wiki/Linearsolver-context)
- [The &lt;nonlinearsolver&gt; context](https://github.com/akva2/IFEM/wiki/Nonlinearsolver-context)
- [The &lt;postprocessing&gt; context](https://github.com/akva2/IFEM/wiki/Postprocessing-context)
