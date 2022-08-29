How to create a Taylor diagram with correlations that vary from -1 to 1 (2 panels).

A seventh example of how to create a Taylor diagram given one set of reference observations and multiple model predictions for the quantity.

This example is a variation on the fourth example (taylor4) where now the Taylor diagram is shown for correlations that vary from -1 to 1 (2 panels). Note that 2 panels will be used by default if any of the correlations are negative.

It supports the following arguments as options. 

_-noshow : No figure is shown if this flag is present_

_-nosave : No figure is saved if this flag is present_

They can be invoked from a command line as, for example, to not show the
plot to allow batch execution: 

$ python taylor7.py -nosave

All functions in the Skill Metrics package are designed to only work with one-dimensional arrays, e.g. time series of observations at a selected location. The one-dimensional data are read in as dictionaries via a pickle file: ref['data'], pred1['data'], pred2['data'], and pred3['data']. The plot is written to a file in Portable Network Graphics (PNG) format.The plot is written to a file in Portable Network Graphics (PNG) format.

The reference data used in this example are cell concentrations of a phytoplankton collected from cruise surveys at selected locations and time. The model predictions are from three different simulations that have been space-time interpolated to the location and time of the sample collection.
![](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/taylor7_example.png)