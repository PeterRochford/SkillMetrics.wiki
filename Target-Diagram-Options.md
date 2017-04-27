Several options are available for customizing the target diagram.

General options:
* 'overlay'
* * 'on' / 'off' (default): Switch to overlay current statistics on target diagram. Only markers will be displayed.

Marker options:
* 'MarkerDisplayed'
* * 'marker' (default): Experiments are represented by individual symbols
* * 'colorBar': Experiments are represented by a color described in a colorbar

OPTIONS when 'MarkerDisplayed' == 'marker'
* 'markerLabel'
* * Labels for markers
* 'markerLabelColor'
* * Marker label color (Default: black)
* 'markerColor'
* * Marker color
* 'markerLegend'
* * 'on' / 'off' (default): Use legend for markers
* 'markerSize'
* * Marker size (Default: 10)

OPTIONS when 'MarkerDisplayed' == 'colorbar'
* 'nonRMSDs'
* * 'on'/ 'off' (default): Values in RMSDs do not correspond to total RMS Differences. (Used to make range of RMSDs values appear above color bar.)
* 'titleColorBar'
* * Title of the colorbar.

Axes options:
* 'ticks'
* * define tick positions (default is that used by axis function)
* 'xtickLabelPos'
* * position of the tick labels along the x-axis (empty by default)
* 'ytickLabelPos'
* * position of the tick labels along the y-axis (empty by default)
* 'equalAxes'
* * 'on' (default) / 'off': Set axes to be equal
* 'limitAxis'
* * Max for the Bias & uRMSD axis

Diagram options:
* 'alpha'
* * Blending of symbol face color (0.0 transparent through 1.0 opaque). (Default : 1.0)
* 'circles'
* * define the radii of circles to draw (default of (maximum RMSDs)*[.7 1], [.7 1] when normalized diagram)
* 'circleLineSpec'
* * Circle line specification (default dashed black, '--k')
* 'circleLineWidth'
* * Circle line width
* 'obsUncertainty'
* * Observational Uncertainty (default of 0)
* 'normalized'
* * 'on' / 'off' (default): normalized target diagram

You can also obtain an exhaustive list of options to customize your Target diagram, by calling the 
target_diagram function without arguments at a Python command line:

``% python``

``>>> import skill_metrics as sm``

``>>> sm.target_diagram()``
