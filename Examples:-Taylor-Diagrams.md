# Purpose

Several example scripts are given below to illustrate how to produce Taylor diagrams in a variety of formats using the Skill Metrics package.

# Taylor Diagram Example 1

How to create a simple Taylor diagram.

A first example of how to create a simple Taylor diagram given one set of reference observations and multiple model predictions for the quantity. The Python code is kept to a minimum.

This example shows how to calculate the required statistics and produce the Taylor diagram. All functions in the Skill Metrics package are designed to only work with one-dimensional arrays, e.g. time series of observations at a selected location. The one-dimensional data are read in as dictionaries via a pickle file: ref['data'], pred1['data'], pred2['data'], and pred3['data']. The plot is written to a file in Portable Network Graphics (PNG) format.The plot is written to a file in Portable Network Graphics (PNG) format.

It supports the following arguments as options.

_-noshow : No figure is shown if this flag is present_

_-nosave : No figure is saved if this flag is present_

They can be invoked from a command line as, for example, to not show the
plot to allow batch execution:

`python taylor1.py -noshow`

The reference data used in this example are cell concentrations of a phytoplankton collected from cruise surveys at selected locations and time. The model predictions are from three different simulations that have been space-time interpolated to the location and time of the sample collection. 
![](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/taylor1_example.png)


# Taylor Diagram Example 2

How to create a simple Taylor diagram that also shows the observational standard deviation.

A second example of how to create a simple Taylor diagram, given one set of reference observations and multiple model predictions for the quantity.

This example is a variation on the first example (taylor1) where now the standard deviation of the observations is also shown.

It supports the following arguments as options. 

_-noshow : No figure is shown if this flag is present_

_-nosave : No figure is saved if this flag is present_

They can be invoked from a command line as, for example, to not show the
plot to allow batch execution: 

`$ python taylor2.py -nosave`

All functions in the SkillMetrics library are designed to only work with one-dimensional arrays, e.g. time series of observations at a selected location. The one-dimensional data are read in as dictionaries via Comma, Separated, 
Value (CSV) files:

`data_files = ['pred1.csv', 'pred2.csv', 'pred3.csv', 'ref.csv']`

This is done to make it easy for people who are new to Python to adapt this script to read their data. Refer to the [Read Data](http://github.com/PeterRochford/SkillMetrics/wiki/Reading-Data) page for usage.  

The plot is written to a file in Portable Network Graphics (PNG) format. Other formats are available by specifying the appropriate file suffix for graphics supported by matplotlib in the `savefig` function. 

The reference data used in this example are cell concentrations of a phytoplankton collected from cruise surveys at selected locations and time. The model predictions are from three different simulations that have been space-time interpolated to the location and time of the sample collection. 

![](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/taylor2_example.png)

??