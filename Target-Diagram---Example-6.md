How to create a target diagram with overlaid markers.

A sixth example of how to create a target diagram given one set of reference observations and multiple model predictions for the quantity.

This example is a variation on the third example (target3) where now a fourth data point having a negative bias is overlaid on an existing target diagram that already has 3 data points with positive bias. It is chosen to have the first 3 data points appear in red while the fourth data point is displayed in blue.

It supports the following arguments as options. 

_-noshow : No figure is shown if this flag is present_

_-nosave : No figure is saved if this flag is present_

They can be invoked from a command line as, for example, to not show the
plot to allow batch execution: 

`python target6.py -noshow`

All functions in the SkillMetrics library are designed to only work with one-dimensional arrays, e.g. time series of observations at a selected location. The one-dimensional data are read in as dictionaries via Comma, Separated, 
Value (CSV) files:

`data_files = ['pred1.csv', 'pred2.csv', 'pred3.csv', 'ref.csv']`

This is done to make it easy for people who are new to Python to adapt this script to read their data. Refer to the [Read Data](http://github.com/PeterRochford/SkillMetrics/wiki/Reading-Data) page for usage.  

The plot is written to a file in Portable Network Graphics (PNG) format. Other formats are available by specifying the appropriate file suffix for graphics supported by matplotlib in the `savefig` function. 

The reference data used in this example are cell concentrations of a phytoplankton collected from cruise surveys at selected locations and time. The model predictions are from three different simulations that have been space-time interpolated to the location and time of the sample collection. The fourth prediction was created by taking the negative of the values of the third prediction for illustration purposes. 
![](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/target6_example.png)