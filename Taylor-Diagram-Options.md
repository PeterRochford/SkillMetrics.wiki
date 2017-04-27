Several options are available for customizing the Taylor diagram.

General options:
* 'numberPanels'
* * 1 or 2: Panels to display (1 for positive correlations, 2 for positive and negative correlations). Default value depends on correlations (CORs)
* 'overlay'
* * 'on' / 'off' (default): Switch to overlay current statistics on Taylor diagram. Only markers will be displayed.
* 'alpha'
* * Blending of symbol face color (0.0 transparent through 1.0 opaque) (Default: 1.0)
* 'axismax'
* * Maximum for the radial contours
* 'colormap'
* * 'on'/ 'off' (default): Switch to map color shading of markers to colormap ('on') or min to max range of RMSDz values ('off'). Set to same value as option 'nonRMSDz'.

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
* * 'on' / 'off' (default): Use legend for markers'
* 'markerSize'
* * Marker size (Default: 10)

OPTIONS when 'MarkerDisplayed' == 'colorbar'
* 'nonRMSDz'
* * 'on'/ 'off' (default): Values in RMSDz do not correspond to total RMS Differences. (Used to make range of RMSDz values appear above color bar.)
* 'titleColorBar'
* * Title of the colorbar.

RMS axis options:
* 'tickRMS'
* * RMS values to plot gridding circles from observation point
* 'colRMS'
* * RMS grid and tick labels color. (Default: green)
* 'showlabelsRMS'
* * 'on' (default) / 'off': Show the RMS tick labels
* 'tickRMSangle'
* * Angle for RMS tick labels with the observation point. Default: 135 deg.
* 'rmsLabelFormat'
* * String format for RMS contour labels, e.g. '0:.2f'. (Default '0', format as specified by str function.)
* 'styleRMS'
* * Linestyle of the RMS grid
* 'widthRMS'
* * Line width of the RMS grid
* 'titleRMS'
* * 'on' (default) / 'off': Show RMSD axis title

STD axis options:
* 'tickSTD'
* * STD values to plot gridding circles from origin
* 'colSTD'
* * STD grid and tick labels color. (Default: black)
* 'showlabelsSTD'
* * 'on' (default) / 'off': Show the STD tick labels
* 'styleSTD'
* * Linestyle of the STD grid
* 'widthSTD'
* * Line width of the STD grid
* 'titleSTD'
* * 'on' (default) / 'off': Show STD axis title
* 'limSTD'
* * Max of the STD axis (radius of the largest circle)

CORRELATION axis options:
* 'tickCOR'
* * CORRELATON grid values
* 'colCOR'
* * CORRELATION grid color. Default: blue
* 'showlabelsCOR'
* * 'on' (default) / 'off': Show the CORRELATION tick labels
* 'styleCOR'
* * Linestyle of the COR grid
* 'widthCOR'
* * Line width of the COR grid
* 'titleCOR'
* * 'on' (default) / 'off': Show CORRELATION axis title

Observation Point options:
* 'markerObs'
* * Marker to use for x-axis indicating observed STD. A choice of 'none' will suppress appearance of marker. (Default 'none')
* 'styleObs'
* * Line style for observation grid line. A choice of empty string ('') will suppress appearance of the grid line. (Default: '')
* 'titleOBS'
* * Label for observation point (Default: '')
* 'widthOBS'
* * Line width for observation grid line

CONTROL options:
* 'checkStats'
* * 'on' / 'off' (default): Check input statistics satisfy Taylor relationship

You can also obtain an exhaustive list of options to customize your Taylor diagram, by calling the 
taylor_diagram function without arguments at a Python command line:

``% python``

``>>> import skill_metrics as sm``

``>>> sm.taylor_diagram()``
