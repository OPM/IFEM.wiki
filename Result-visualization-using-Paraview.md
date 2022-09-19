Visualizing results from IFEM using Paraview is a two-step process.

1) Write HDF5 output from IFEM, using either the command-line argument `-hdf5`,
   or the input file tag &lt;hdf5&gt; in [&lt;postprocessing&gt;](https://github.com/OPM/IFEM/wiki/Postprocessing-context)
2) Convert results to a suitable format for paraview using the [SISO](https://github.com/TheBB/SISO/) tool.
