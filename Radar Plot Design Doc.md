### Description
A Radar Plot is a plot that essentially maps certain metrics / attributes to points on a circular graph, connecting the points and the filling the center to show a plot growing from the center, mainly good for seeing outliers throughout the metric values.
https://en.wikipedia.org/wiki/Radar_chart

### Example usage
```
function makeExampleRadarPlot(svg) {
  var data = [{category: "speed", average_judged_value: 8},
              {category: "power", average_judged_value: 3},
              {category: "stamina", average_judged_value: 5}];
  var rScale = new Scale.Linear();
  var thetaScale = new Scale.Ordinal();
  var radarPlot = new Radar(rScale, thetaScale).addDataset(data)
                                               .project("metric", "category", thetaScale)
                                               .project("value", "average_judged_value", rScale)
                                               .renderTo(svg);
}
```

### Visualization
To keep with the separate component idea, the radar plot itself will have none of the axes / labels attached to the plot, meaning it is essentially only the polygon drawn in the center where the tips extend out in accordance with the value of the respective attribute.  The points will start at the top and then rotate evenly clockwise.

In the case of multiple datasets, the radar plots will overlap on top of each other, using a default color scale to differentiate between the plots.

### Input Data Structure
Each dataset will be assumed to look like the following by default:

`[{metric: "attr1", value: 5}, {metric: "attr2", value: 7}, {metric: "attr3", value: 10}]`

This means that the default accessor to extract the metric name will be 'metric' and the default accessor to extract the value will be 'value'.
As seen above, this means the current idea will be to expect that the metric is a string and that the value is a number.

### V1
* Given normal data, this should plot in accordance.
* Allow the user to use project to access the metric / value of their data.
* Project a default color scale.

### Parent class
**Choice: Plot**

Radar plots should theoretically extend from a new class RThetaPlot (having a scale that marks r values to pixels and a scale that marks theta domain values to angles), however that class does not currently exist.

A closer, viable alternative is NewStylePlot mainly to align with the architectural switch for all plots to use the multiple dataset idea.  However, in the current state, this cannot be done since NewStylePlot extends from XYPlot, which does not apply to radar plots.

This leaves for radar plots to extend from the parent Plot class borrowing many resources from NewStylePlot to incorporate the addDataset idea.  However this is a pain point and should hopefully be resolved in the near future.

### Constructor Signature
**(rScale: Abstract.Scale<R, number>, thetaScale: Scale.Ordinal)**

Should mirror the eventual RTheta plot structure, no extra info will be needed.  Note this does not handle the multiple r scale case.  That bridge will be built when we need to cross it.

### Instance variables
**protected**

public _datasetKeysInOrder: string[] - Borrowed from NewStylePlot for multiple datasets

public _key2DatasetDrawerKey: D3.Map<DatasetDrawerKey> - Borrowed from NewStylePlot for multiple datasets

public _rScale: Abstract.Scale<R, number> - Scale to map values in each datum to the pixel distance from the center

public _thetaScale: Scale.Ordinal - Scale to map metric names to their relevant theta value (in radians)

**private**

private nextSeriesIndex: number - Borrowed from NewStylePlot for multiple datasets

private radarData: any[] - Holds shallow transform of the data to for easier usage later

private _metrics: string[] - Ordered container to hold the metrics associated with this plot

### Methods
metrics - retrieves a shallow copy of the metrics

`public metrics(): string[] { return copy of current_metrics }`

_computeLayout - after layout is computed, set the range of the scales

```
public _computeLayout()
  _computeLayout() from parent
  set rScale range to [0, maxRadius]
  set thetaScale range [0, 2PI - offset]
```

public _onDatasetUpdate - radars the data every time data is updated

`public _onDatasetUpdate() have parent react to dataset updating then radar data `

public _getDrawer - creates a polygon drawer with the given key

`public _getDrawer(key: string): Abstract._Drawer { construct polygon drawer with given key }`

_generateAttrToProjector - sets default attributes and a pointMapper function that maps a datum to a point string

```
public _generateAttrToProjector()
  get attrToProjector from from parent
  create function pointMapper (d: any)
    return the mapping from metrics to
      take current metric
      set scaledValue to rScale(d[metric])
      set angle to thetaScale(metric)
      set rotatedCoordinates according to scaledValue / angle
      set translatedCoordinates to move polygon to center
      return translateCoordinates + rotatedCoordinates
  set points attribute of attrToProjector to pointMapper
  set fill attribute of attrToProjector to default color "steelblue"
  set opacity attribute of attrToProjector to default opacity 0.7
```

public _paint - draws each polygon in accordance with the radarData
```
public _paint()
  get attrHash from _generateAttrToProjector
  get datasets from _getDatasetsInOrder
  for each drawer, index in _getDrawersInOrder
    set animator to getAnimator if animating else null animator
    draw using radarData[index], attrHash, animator
```

private maxRadius - gets the maximum radius for this plot to use

`private maxRadius() { return Math.min(this.width(), this.height()) / 2; }`

private radar - resets radarData and metrics and sets these variables from current datasets

```
private radar()
  reset radarData
  reset _metrics
  for each dataset in _getDatasetsInOrder
    create radarDatum
    for each datum in dataset's data
      set metric to datum's metric
      set metric to datum's value
      add metric to _metrics if nonexistent
      set radarDatum[metric] to value
    push radarDatum to radarData
```