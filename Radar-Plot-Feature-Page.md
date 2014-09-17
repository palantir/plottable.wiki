### Description
A Radar Plot is a plot that essentially maps certain metrics / attributes to points on a circular graph, connecting the points and the filling the center to show a plot growing from the center, mainly good for seeing outliers throughout the metric values.
https://en.wikipedia.org/wiki/Radar_chart

### Parent class
**Choice: Plot**

In the current code structure, radar plots should theoretically extend from a new class RThetaPlot (having a scale that marks r values to pixels and a scale that marks theta domain values to angles), however that class does not currently exist.

A closer, viable alternative is NewStylePlot mainly to align with the architectural switch for all plots to use the multiple dataset idea.  However, in the current state, this cannot be done since NewStylePlot extends from XYPlot, which does not apply to radar plots.

This leaves for radar plots to extend from the parent Plot class borrowing many resources from NewStylePlot to incorporate the addDataset idea.  However this is a pain point and should hopefully be resolved in the near future.