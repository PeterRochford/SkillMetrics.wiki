How to create a figure with multiple target diagrams using subplots.

A ninth example of how to create a target diagram given five sets of data,
each set composed by the statistics of the observation of five different models,
and each set referring to a different forecasting time. This example shows the
high level of customization possible using the capability to directly pass in 
subplot axes to create high quality figures for journal publications. Note this 
level of customization requires the user have a high level of proficiency with 
Python. 

It supports the following arguments as options. 

_-noshow : No figure is shown if this flag is present_

_-nosave : No figure is saved if this flag is present_

-output_file : Defines the output file name

They can be invoked from a command line as, for example, to not show the
plot to allow batch execution: 

$ python target9.py -noshow

Mock data is used in the example.

This example was based on the Taylor 14 example that was provided courtesy of Andre D. L. Zanchetta.

![](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/target9_example.png)