### Description
A Radar Plot is a plot that essentially maps certain metrics / attributes to points on a circular graph, connecting the points and the filling the center to show a plot growing from the center, mainly good for seeing outliers throughout the metric values.
https://en.wikipedia.org/wiki/Radar_chart

### Visualization
To keep with the separate component idea, the radar plot itself will have none of the axes / labels attached to the plot, meaning it is essentially only the polygon drawn in the center where the tips extend out in accordance with the value of the respective attribute.  The points will start at the top and then rotate evenly clockwise.

In the case of multiple datasets, the radar plots will overlap on top of each other, using a default color scale to differentiate between the plots.

### Input Data Structure
Each dataset will be assumed to look like the following by default:

`[{metric: "attr1", value: 5}, {metric: "attr2", value: 7}, {metric: "attr3", value: 10}]`

This means that the default accessor to extract the metric name will be 'metric' and the default accessor to extract the value will be 'value'.
As seen above, this means the current idea will be to expect that the metric is a string and that the value is a number.

### Parent class
**Choice: Plot**

In the current code structure, radar plots should theoretically extend from a new class RThetaPlot (having a scale that marks r values to pixels and a scale that marks theta domain values to angles), however that class does not currently exist.

A closer, viable alternative is NewStylePlot mainly to align with the architectural switch for all plots to use the multiple dataset idea.  However, in the current state, this cannot be done since NewStylePlot extends from XYPlot, which does not apply to radar plots.

This leaves for radar plots to extend from the parent Plot class borrowing many resources from NewStylePlot to incorporate the addDataset idea.  However this is a pain point and should hopefully be resolved in the near future.

### Instance variables
public _datasetKeysInOrder: string[] - Borrowed from NewStylePlot for multiple datasets
public _key2DatasetDrawerKey: D3.Map<DatasetDrawerKey> - Borrowed from NewStylePlot for multiple datasets
public _rScale: Abstract.Scale<R, number> - Scale to map values in each datum to the pixel distance from the center
public _thetaScale: Scale.Ordinal - Scale to map metric names to their relevant theta value (in radians)
private nextSeriesIndex: number - Borrowed from NewStylePlot for multiple datasets
private _metrics: string[] - Ordered container to hold the metrics associated with this plot
private radarData: any[] - Holds shallow transform of the data to for easier usage later

### Constructor Signature
**(rScale: Abstract.Scale<R, number>, thetaScale: Scale.Ordinal)**

Should mirror the eventual RTheta plot structure, no extra info will be needed.  Note this does not handle the multiple r scale case.  That bridge will be built when we need to cross it.

### Methods
metrics - retrieves a shallow copy of the metrics

`public metrics() { return copy of current_metrics }`

addDataset - does exact same thing as NewStylePlot version

`public addDataset(key: string, dataset: Dataset): Radar<R>'

'public addDataset(key: string, dataset: any[]): Radar<R>'

'public addDataset(dataset: Dataset): Radar<R>'

'public addDataset(dataset: any[]): Radar<R>'

'public addDataset(keyOrDataset: any, dataset?: any): Radar<R>'`