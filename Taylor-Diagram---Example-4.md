How to create a Taylor diagram with a legend plus suppressed axes titles.

A fourth example of how to create a Taylor diagram given one set of reference observations and multiple model predictions for the quantity.

This example is a variation on the third example (taylor3) where now a legend is added, and axes titles are suppressed. Note that symbols are used for the points when requesting a legend.

All functions in the Skill Metrics package are designed to only work with one-dimensional arrays, e.g. time series of observations at a selected location. The one-dimensional data are read in as dictionaries via a pickle file: ref['data'], pred1['data'], pred2['data'], and pred3['data']. The plot is written to a file in Portable Network Graphics (PNG) format.The plot is written to a file in Portable Network Graphics (PNG) format.

The reference data used in this example are cell concentrations of a phytoplankton collected from cruise surveys at selected locations and time. The model predictions are from three different simulations that have been space-time interpolated to the location and time of the sample collection.
![](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/taylor4_example.png)