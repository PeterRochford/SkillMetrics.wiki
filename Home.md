# Summary

This package contains a collection of functions for calculating the skill of model predictions against observations. It includes metrics such as root-mean-square-error (RMSE) difference, centered root-mean-square (RMS) difference, and skill score (SS), as well as a collection of functions for producing target and Taylor diagrams. The more valuable feature of the toolbox are the plotting functions for target and Taylor diagrams and the ability to easily customize the diagrams.

# Installation

To install the package simply use the pip3 command:

`pip3 install SkillMetrics`

If you are upgrading the package then include the upgrade option:

`pip3 install SkillMetrics --upgrade`

Note that SkillMetrics now only supports Python 3 because Python 2 has been deprecated. Using `pip` to install may therefore not work. 

# Diagram Examples

The target and Taylor diagrams produced by the several examples posted on this wiki can be viewed by following the links shown below. This is a useful starting point for users looking to identify the best example from which to begin creating a diagram for their specific need by modifying the accompanying Python script.

* [Target Diagrams](https://github.com/PeterRochford/SkillMetrics/wiki/Target-Diagram-Examples)
* [Taylor Diagrams](https://github.com/PeterRochford/SkillMetrics/wiki/Taylor-Diagram-Examples)

It is expected that examples will be added over time as the SkillMetrics package continues to evolve. So, revisit this page whenever the need arises to produce new diagrams. 

# Tutorial

An easy tutorial is provided here in the form of a series of example scripts to illustrate how to produce target and Taylor diagrams in a variety of formats using the Skill Metrics package. For background information on target diagrams the reader is referred to Jolliff et al. (2009) and for Taylor diagrams to the primer. There are 7 examples for target diagrams and 8 examples for Taylor diagrams that successively progress from very simple to more customized figures. These series of examples provide an easy tutorial on how to use the various options of the target_diagram and taylor_diagram functions. They also provide a quick reference in future for how to produce the diagrams with specific features. The diagrams produced by each script are in Portable Network Graphics (PNG) format and have the same file name as the script with a "png" suffix. Examples of the diagrams produced can be found in the Examples folder with the same file name as the script and ending in '_example.png'. For example the diagram produced by target1.m is named target1_example.png. All target diagram examples require the target_data.pkl file while the Taylor examples require the taylor_data.pkl file. Follow the links below to navigate each of the target and Taylor diagram examples.

Examples will be added over time as the SkillMetrics package continues to evolve. 

## Target Diagrams
* [Target Diagram Options](https://github.com/PeterRochford/SkillMetrics/wiki/Target-Diagram-Options)
* [Example 1](https://github.com/PeterRochford/SkillMetrics/wiki/Examples:-Target-Diagrams#target-diagram-example-1) ([target1.py](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/target1.py), [target1.png](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/target1_example.png), data file: [phytoplankton_data.zip](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/phytoplankton_data.zip))
* [Example 2](https://github.com/PeterRochford/SkillMetrics/wiki/Examples:-Target-Diagrams#target-diagram-example-2) ([target2.py](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/target2.py), [target2.png](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/target2_example.png), data file: [phytoplankton_data.zip](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/phytoplankton_data.zip))
* [Example 3](https://github.com/PeterRochford/SkillMetrics/wiki/Examples:-Target-Diagrams#target-diagram-example-3) ([target3.py](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/target3.py), [target3.png](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/target3_example.png), data file: [phytoplankton_data.zip](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/phytoplankton_data.zip))
* [Example 4](https://github.com/PeterRochford/SkillMetrics/wiki/Examples:-Target-Diagrams#target-diagram-example-4) ([target4.py](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/target4.py), [target4.png](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/target4_example.png), data file: [phytoplankton_data.zip](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/phytoplankton_data.zip))
* [Example 5](https://github.com/PeterRochford/SkillMetrics/wiki/Examples:-Target-Diagrams#target-diagram-example-5) ([target5.py](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/target5.py), [target5.png](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/target5_example.png), data file: [phytoplankton_data.zip](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/phytoplankton_data.zip))
* [Example 6](https://github.com/PeterRochford/SkillMetrics/wiki/Examples:-Target-Diagrams#target-diagram-example-6) ([target6.py](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/target6.py), [target6.png](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/target6_example.png), data file: [phytoplankton_data.zip](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/phytoplankton_data.zip))
* [Example 7](https://github.com/PeterRochford/SkillMetrics/wiki/Examples:-Target-Diagrams#target-diagram-example-7) ([target7.py](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/target7.py), [target7.png](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/target7_example.png), data file: [phytoplankton_data.zip](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/phytoplankton_data.zip))
* [Example 8](https://github.com/PeterRochford/SkillMetrics/wiki/Examples:-Target-Diagrams#target-diagram-example-8) ([target8.py](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/target8.py), [target8.png](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/target8_example.png), data file: [Mekong_Basin_data.pkl](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/Mekong_Basin_data.pkl))
* [Example 9](https://github.com/PeterRochford/SkillMetrics/wiki/Examples:-Target-Diagrams#target-diagram-example-9) ([target9.py](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/target9.py), [target9.png](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/target9_example.png))
* [Example 10](https://github.com/PeterRochford/SkillMetrics/wiki/Examples:-Target-Diagrams#target-diagram-example-10) ([target10.py](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/target10.py), [target10.png](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/target10_example.png), data file: [phytoplankton_data.zip](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/phytoplankton_data.zip))
* [Example 11](https://github.com/PeterRochford/SkillMetrics/wiki/Examples:-Target-Diagrams#target-diagram-example-11) ([target11.py](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/target11.py), [target11.png](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/target11_example.png), data file: [Farmington_River_data.pkl3](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/Farmington_River_data.pkl3)

## Taylor Diagrams
* [Taylor Diagram Options](https://github.com/PeterRochford/SkillMetrics/wiki/Taylor-Diagram-Options)
* [Example 1](https://github.com/PeterRochford/SkillMetrics/wiki/Examples:-Taylor-Diagrams#taylor-diagram-example-1) ([taylor1.py](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/taylor1.py), [taylor1.png](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/taylor1_example.png), data file: [phytoplankton_data.zip](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/phytoplankton_data.zip))
* [Example 2](https://github.com/PeterRochford/SkillMetrics/wiki/Examples:-Taylor-Diagrams#taylor-diagram-example-2) ([taylor2.py](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/taylor2.py), [taylor2.png](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/taylor2_example.png), data file: [phytoplankton_data.zip](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/phytoplankton_data.zip))
* [Example 3](https://github.com/PeterRochford/SkillMetrics/wiki/Examples:-Taylor-Diagrams#taylor-diagram-example-3) ([taylor3.py](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/taylor3.py), [taylor3.png](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/taylor3_example.png), data file: [phytoplankton_data.zip](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/phytoplankton_data.zip))
* [Example 4](https://github.com/PeterRochford/SkillMetrics/wiki/Examples:-Taylor-Diagrams#taylor-diagram-example-4) ([taylor4.py](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/taylor4.py), [taylor4.png](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/taylor4_example.png), data file: [phytoplankton_data.zip](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/phytoplankton_data.zip))
* [Example 5](https://github.com/PeterRochford/SkillMetrics/wiki/Examples:-Taylor-Diagrams#taylor-diagram-example-5) ([taylor5.py](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/taylor5.py), [taylor5.png](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/taylor5_example.png), data file: [phytoplankton_data.zip](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/phytoplankton_data.zip))
* [Example 6](https://github.com/PeterRochford/SkillMetrics/wiki/Examples:-Taylor-Diagrams#taylor-diagram-example-6) ([taylor6.py](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/taylor6.py), [taylor6.png](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/taylor6_example.png), data file: [phytoplankton_data.zip](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/phytoplankton_data.zip))
* [Example 7](https://github.com/PeterRochford/SkillMetrics/wiki/Examples:-Taylor-Diagrams#taylor-diagram-example-7) ([taylor7.py](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/taylor7.py), [taylor7.png](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/taylor7_example.png), data file: [phytoplankton_data.zip](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/phytoplankton_data.zip))
* [Example 8](https://github.com/PeterRochford/SkillMetrics/wiki/Examples:-Taylor-Diagrams#taylor-diagram-example-8) ([taylor8.py](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/taylor8.py), [taylor8.png](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/taylor8_example.png), data file: [phytoplankton_data.zip](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/phytoplankton_data.zip))
* [Example 9](https://github.com/PeterRochford/SkillMetrics/wiki/Examples:-Taylor-Diagrams#taylor-diagram-example-9) ([taylor9.py](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/taylor9.py), [taylor9.png](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/taylor9_example.png), data file: [phytoplankton_data.zip](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/phytoplankton_data.zip))
* [Example 10](https://github.com/PeterRochford/SkillMetrics/wiki/Examples:-Taylor-Diagrams#taylor-diagram-example-10) ([taylor10.py](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/taylor10.py), [taylor10.png](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/taylor10_example.png), data file: [Farmington_River_data.pkl](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/Farmington_River_data.pkl3))
* [Example 11](https://github.com/PeterRochford/SkillMetrics/wiki/Examples:-Taylor-Diagrams#taylor-diagram-example-11) ([taylor11.py](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/taylor11.py), [taylor11.png](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/taylor11_example.png))
* [Example 12](https://github.com/PeterRochford/SkillMetrics/wiki/Examples:-Taylor-Diagrams#taylor-diagram-example-12) ([taylor12.py](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/taylor12.py), [taylor12.png](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/taylor12_example.png), data file: [Mekong_Basin_data.pkl](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/Mekong_Basin_data.pkl))
* [Example 13](https://github.com/PeterRochford/SkillMetrics/wiki/Examples:-Taylor-Diagrams#taylor-diagram-example-13) ([taylor13.py](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/taylor13.py), [taylor13.png](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/taylor13_example.png), data file: [Mekong_Basin_data_interannual.pkl](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/Mekong_Basin_data_interannual.pkl))
* [Example 14](https://github.com/PeterRochford/SkillMetrics/wiki/Examples:-Taylor-Diagrams#taylor-diagram-example-14) ([taylor14.py](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/taylor14.py), [taylor14.png](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/taylor14_example.png), data file: [phytoplankton_data.zip](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/phytoplankton_data.zip))
* [Example 15](https://github.com/PeterRochford/SkillMetrics/wiki/Examples:-Taylor-Diagrams#taylor-diagram-example-15) ([taylor15.py](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/taylor15.py), [taylor15.png](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/taylor15_example.png), data file: [Farmington_River_data.pkl3](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/Farmington_River_data.pkl3))

## All Statistics

There is also a simple program in the Examples folder ([all_stats.py](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/all_stats.py)) that provides examples of how to calculate the various skill metrics used or available in the toolbox. All the calculated skill metrics are written to an Excel file for easy viewing and manipulation. The script requires the [target_data.pkl](https://github.com/PeterRochford/SkillMetrics/blob/master/Examples/target_data.pkl) file. 

* [bias](https://github.com/PeterRochford/SkillMetrics/blob/master/skill_metrics/bias.py) : Calculate the bias between two variables
* [bias_percent](https://github.com/PeterRochford/SkillMetrics/blob/master/skill_metrics/bias_percent.py) : Calculate the percentage bias between two variables
* [brier_score](https://github.com/PeterRochford/SkillMetrics/blob/master/skill_metrics/brier_score.py) : Calculate Brier score (BS) between two variables
* [centered_rms_dev](https://github.com/PeterRochford/SkillMetrics/blob/master/skill_metrics/centered_rms_dev.py) : Calculate centered root-mean-square difference (CRMSD, E') between two variables
* [check_taylor_stats](https://github.com/PeterRochford/SkillMetrics/blob/master/skill_metrics/check_taylor_stats.py) : Checks input statistics satisfy Taylor diagram relation to <1%.
* [kling_gupta_eff09](https://github.com/PeterRochford/SkillMetrics/blob/master/skill_metrics/kling_gupta_eff09.py) : Calculate the Kling-Gupta efficiency from 2009 paper (KGE09) between two variables
* [kling_gupta_eff12](https://github.com/PeterRochford/SkillMetrics/blob/master/skill_metrics/kling_gupta_eff12.py) : Calculate the Kling-Gupta efficiency from 2012 paper (KGE12) between two variables
* [nash_sutcliffe_eff](https://github.com/PeterRochford/SkillMetrics/blob/master/skill_metrics/nash_sutcliffe_eff.py) : Calculate Nash-Sutcliffe efficiency between two variables
* [rmsd](https://github.com/PeterRochford/SkillMetrics/blob/master/skill_metrics/rmsd.py) : Calculate the root-mean-square deviation (RMSD) between two variables
* [skill_score_brier](https://github.com/PeterRochford/SkillMetrics/blob/master/skill_metrics/skill_score_brier.py) : Calculate Brier skill score (BSS) between two variables
* [skill_score_murphy](https://github.com/PeterRochford/SkillMetrics/blob/master/skill_metrics/skill_score_murphy.py) : Calculate non-dimensional skill score (SS) between two variables

# Plotting Options

A list of the currently available plotting options for the diagrams can be found by following the links below:
* [target diagram](https://github.com/PeterRochford/SkillMetrics/wiki/Target-Diagram-Options)
* [Taylor diagram](https://github.com/PeterRochford/SkillMetrics/wiki/Taylor-Diagram-Options)

# Reading Data

Functions are provided for reading data for which skill metrics and diagrams are desired as a courtesy to users. However, these functions are **not** included within the skill_metrics module. Refer to the [Reading Data](https://github.com/PeterRochford/SkillMetrics/wiki/Reading-Data) Wiki page for the list of available functions and how to use.

# Trouble Shooting

For problems encountered using the package refer to the [FAQ](https://github.com/PeterRochford/SkillMetrics/wiki/FAQ) page of the Wiki.

# How to cite SkillMetrics

Peter A. Rochford (2016) SkillMetrics: A Python package for calculating the skill of model predictions against observations, https://github.com/PeterRochford/SkillMetrics

```
@misc{rochfordskillmetrics, 
  title={SkillMetrics: A Python package for calculating the skill of model predictions against observations}, 
  author={Peter A. Rochford}, 
  year={2016}, 
  url={https://github.com/PeterRochford/SkillMetrics}
}
```

# References

* Jolliff, J. K., J. C. Kindle, I. Shulman, B. Penta, M. Friedrichs, R. Helber, and R. Arnone (2009), Summary diagrams for coupled hydrodynamic-ecosystem model skill assessment, J. Mar. Sys., 76(1-2), 64-82, [doi:10.1016/j.jmarsys.2008.05.014](https://www.sciencedirect.com/science/article/abs/pii/S0924796308001140)
* Taylor, K. E. (2001) Summarizing multiple aspects of model performance in a single diagram, J. Geophys. Res., 106(D7), 7183–7192, [doi:10.1029/2000JD900719](http://www-pcmdi.llnl.gov/about/staff/Taylor/CV/Taylor_2001_JGR.pdf).
