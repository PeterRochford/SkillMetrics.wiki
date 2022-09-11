How to create a target diagram with a legend plus changed marker colors and circles.

A fourth example of how to create a target diagram given one set of reference observations and multiple model predictions for the quantity.

This example is a variation on the third example (target3) where now a legend is added, the marker colors are changed, and the radii of circles to draw are specified. Note that symbols are used for the points when
requesting a legend.

It supports the following arguments as options. 

_-noshow : No figure is shown if this flag is present_

_-nosave : No figure is saved if this flag is present_

They can be invoked from a command line as, for example, to not show the
plot to allow batch execution: 

`python target4.py -noshow`

All functions in the SkillMetrics library are designed to only work with one-dimensional arrays, e.g. time series of observations at a selected location. The one-dimensional data are read in as dictionaries via Comma, Separated, 
Value (CSV) files:

`data_files = ['pred1.csv', 'pred2.csv', 'pred3.csv', 'ref.csv']`

This is done to make it easy for people who are new to Python to adapt this script to read their data. Refer to the [Read Data](http://github.com/PeterRochford/SkillMetrics/wiki/Reading-Data) page for usage.  

The plot is written to a file in Portable Network Graphics (PNG) format. Other formats are available by specifying the appropriate file suffix for graphics supported by matplotlib in the `savefig` function. 

The reference data used in this example are cell concentrations of a phytoplankton collected from cruise surveys at selected locations and time. The model predictions are from three different simulations that have been space-time interpolated to the location and time of the sample collection. 

![](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/target4_example.png)