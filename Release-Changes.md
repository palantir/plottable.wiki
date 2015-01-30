# v0.42.0

## Features
### InterpolatedColorLegend
`InterpolatedColorLegend` has been added. This `Component` visualizes a `Scale.InterpolatedColor`, providing some context as to what the colors represent. The constructor:
```Typescript
constructor(interpolatedColorScale: Scale.InterpolatedColor, orientation?: string, formatter?: Formatter);
```
The `InterpolatedColorLegend` supports three orientations: "horizontal" (shown above), "left", and "right":
<left / right>

It also accepts a `Formatter` (the same kind passed to an `Axis`), which can be used to format the labels:
<formatter>

### getAllSelections()
The getAllSelections() API has been introduced on plots.  In our effort to be more flexible especially for more customizable interactions, we have introduced a new API call that will allow users to retrieve all of the plot D3 selections from a given plot.  The selections gotten is specific to the plot: the rectangles on a bar plot, the circles on a scatter plot, etc.  Note that the return type is a D3 Selection.  We feel that in order for users to have flexibility, we should let D3/Javascript define the bounds of what users can do.

## Bugfixes
* Pie plots now throw warnings in the console when you attempt to populate them with negative data values ([1505](https://github.com/palantir/plottable/issues/1505))
 
## API Breaks
* `barPlot.getAllBars()` has been removed in favor of the getAllSelections() API.

### Typescript API Breaks

## Other notes

## Upgrade Instructions
* If you were using `barPlot.getAllBars()`, please replace that call with `barPlot.getAllSelections()`.

## Future Changes
* In accordance with the getSelections() API, we are planning to enable getting the selections for some dataset(s).  Also, we plan to use an API structure possibly similar to barPlot.getBars() in order to get the selections given an extent or a point.  We also are possibly adding a capability to filter the above results by dataset.

### Release Song
