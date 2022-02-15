The input format in IFEM is xml-based. If you do not know the general anatomy of an XML file, we suggest you go [read](http://www.w3schools.com/xml/xml_whatis.asp) about it.

### IFEM conventions
In general, an XML tag is of the format
``` xml
  <tag attribute="something">somevalue</tag>
```
For convenience, IFEM also allows you to use
``` xml
  <tag attribute="something" value="somevalue"/>
```
if the "somevalue" is of a basic type (like _int_, _double_, _bool_, etc.).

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

The &lt;simulation&gt; tag is the root tag and shall always be present. Additionally, all contexts can be used in an application-specific super-context. The settings will then only be applied to the particular (sub)-solver.

You can use include statements and put parts of an input file in another file.
```xml
<simulation>
  <include>geometry.xinp</include>
   ...
</simulation>
```

The input file is preparsed, and the contents of the included file replaces the include tag, i.e., with
```xml
<geometry>
  <patchfile>foo.g2</patchfile>
</geometry>
```
in geometry.xinp, the final parsed input would look like
```xml
<simulation>
  <geometry>
    <patchfile>foo.g2</patchfile>
  </geometry>
</simulation>
```

### Available contexts
- [The &lt;adaptive&gt; context](Adaptive-context "wikilink")
- [The &lt;anasol&gt; context](Anasol-context "wikilink")
- [The &lt;boundaryconditions&gt; context](Boundaryconditions-context "wikilink")
- [The &lt;discretization&gt; context](Discretization-context "wikilink")
- [The &lt;eigensolver&gt; context](Eigensolver-context "wikilink")
- [The &lt;geometry&gt; context](Geometry-context "wikilink")
- [The &lt;initialconditions&gt; context](Initialconditions-context "wikilink")
- [The &lt;linearsolver&gt; context](Linearsolver-context "wikilink")
- [The &lt;newmarksolver&gt; context](Newmarksolver-context "wikilink")
- [The &lt;nonlinearsolver&gt; context](Nonlinearsolver-context "wikilink")
- [The &lt;postprocessing&gt; context](Postprocessing-context "wikilink")
- [The &lt;restart&gt; context](Restart-context "wikilink")
- [The &lt;timestepping&gt; context](Timestepping-context "wikilink")
