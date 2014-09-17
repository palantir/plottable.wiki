### Description
A Radar Plot is a plot that essentially maps certain metrics / attributes to points on a circular graph, connecting the points and the filling the center to show a plot growing from the center, mainly good for seeing outliers throughout the metric values.
https://en.wikipedia.org/wiki/Radar_chart

### Parent class
**Choice: Plot**

In the current code structure, radar plots should theoretically extend from NewStylePlot to align with the architectural switch for all plots to use the multiple dataset idea.  However, in the current state, this is not to be