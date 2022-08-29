How to create a Taylor diagram with labelled data points and modified axes.

A third example of how to create a Taylor diagram given one set of reference observations and multiple model predictions for the quantity.

This example is a variation on the first example (taylor1) where now the data points are labelled and axes properties are specified. The number format is also specified for the RMS contour labels.

It supports the following arguments as options. 

_-noshow : No figure is shown if this flag is present_

_-nosave : No figure is saved if this flag is present_

They can be invoked from a command line as, for example, to not show the
plot to allow batch execution: 

$ python taylor3.py -nosave

All functions in the Skill Metrics package are designed to only work with one-dimensional arrays, e.g. time series of observations at a selected location. The one-dimensional data are read in as dictionaries via a pickle file: ref['data'], pred1['data'], pred2['data'], and pred3['data']. The plot is written to a file in Portable Network Graphics (PNG) format.The plot is written to a file in Portable Network Graphics (PNG) format.

The reference data used in this example are cell concentrations of a phytoplankton collected from cruise surveys at selected locations and time. The model predictions are from three different simulations that have been space-time interpolated to the location and time of the sample collection.
![](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/taylor3_example.png)