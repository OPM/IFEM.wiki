```xml
<restart step="10">results.hdf5</restart>
```
The **&lt;restart&gt;** context is used for time-dependent simulations to specify a restart from a previous simulation.

Attributes:
- _step_ - The time increment to restart the simulation from

Value: Name of the hdf5-file containing serialized results from an earlier execution of this simulation.
