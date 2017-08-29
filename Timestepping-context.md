## The _timestepping_ context

The &lt;timestepping&gt; context is used to control time stepping for unsteady simulators.

**Example1:**
``` xml
  <timestepping start="0.0" end="1.0" dt="0.1"/>
```
Simple time stepping between 0.0 and 1.0 with a constant time step.

**Example2:**
``` xml
  <timestepping>
    <step start="0.0" end="1.0" graded="true">0.1 0.01</step>
    <step>0.005 0.005</step>
  </timestepping>
```
Time stepping between 0.0 and 1.0 with a geometric distribution between 0.1 and 0.01 for the time steps,
then two steps of size 0.005, giving a final time of 1.01.