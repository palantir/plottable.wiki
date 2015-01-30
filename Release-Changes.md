# v0.42.0

## Features
### InterpolatedColorLegend
`InterpolatedColorLegend` has been added. This `Component` visualizes a `Scale.InterpolatedColor`, providing some context as to what the colors represent. The constructor:
```Typescript
constructor(interpolatedColorScale: Scale.InterpolatedColor, orientation?: string, formatter?: Formatter);
```
The `InterpolatedColorLegend` supports three orientations: "horizontal" (default, shown above), "left", and "right":
<left / right>

It also accepts a `Formatter` (the same kind passed to an `Axis`), which can be used to format the labels:
<formatter>

### getAllSelections()
The `getAllSelections()` method has been added to `Plot`s. This method retrieves the DOM nodes associated with a `Plot`'s visualization as a `D3.Selection`: on a `Plot.Line`, it will retrieve the `<path>` elements, on a `Plot.Scatter` it will retrieve the `<circle>`s, etc. This API point should open up more possibilities for dynamic styling and interactivity.

## Bugfixes
* `Plot.Pie` now displays warnings in the console when if populated with negative data values ([1505](https://github.com/palantir/plottable/issues/1505)). As before, console warnings can be suppressed by setting `Plottable.Config.SHOW_WARNINGS` to `false`.
 
## API Breaks
* `barPlot.getAllBars()` has been removed in favor of `getAllSelections()`.

### Typescript API Breaks

## Other notes

## Upgrade Instructions
* If you were using `barPlot.getAllBars()`, please replace that call with `barPlot.getAllSelections()`.

## Future Changes
* In accordance with the getSelections() API, we are planning to enable getting the selections for some dataset(s).  Also, we plan to use an API structure possibly similar to barPlot.getBars() in order to get the selections given an extent or a point.  We also are possibly adding a capability to filter the above results by dataset.

### Release Song
