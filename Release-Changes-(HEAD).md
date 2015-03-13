# v0.48.0

## Features

### Exclude argument in `getAllSelections()`
`plot.getAllSelections()` now takes an exclude argument:
```Typescript
public getAllSelections(datasetKeys?: string | string[], exclude = false): D3.Selection
```
The optional `exclude` argument that defaults to **false**.  If `exclude` is set to **true**, then all `Dataset`s in the `Plot` will be queried *except* the ones specified by the `datasetKeys` argument.

### `getAllPlotData()`
`plot.getAllPlotData()` returns a `PlotData` object containing all of the data, pixelPoints, and the selections for the specified `Dataset`(s):
```Typescript
export type PlotData = {
  data: any[];
  pixelPoints: Point[];
  selection: D3.Selection;
}
```

### `SymbolGenerator`s
A `SymbolGenerator` is a function that, given a datum and index, returns a `String` representing the `d` attribute of an SVG `<path>` element:
```Typescript
type SymbolGenerator = (datum: any, index: number) => string;
```
The `SymbolGenerator` produces a path-string assuming the `<path>` has a 100px by 100px space in which to render.
Some default `SymbolGenerator` have been included under `Plottable.SymbolGenerators.d3Symbol()`; for example,
```Javascript
Plottable.SymbolGenerators.d3Symbol("square");
```
returns a `SymbolGenerator` that draws squares. The supported symbol types are "circle", "square", "cross", "diamond", "triangle-up", and "triangle-down".

### Symbols on `Plot.Scatter`
Scatter plots in Plottable used to render circle elements when plotting the data points.  Now they render path elements, which are known as Symbols in Plottable.  These Symbols are created by using a `SymbolGenerator` that is passed into the plot.

A `SymbolGenerator` is a function that takes in a datum and an index as arguments and returns a string expressed in the svg path language under the assumption that the resulting path resides within a 100-by-100 pixel square.

In accordance, we have taken D3's Symbol Generator (https://github.com/mbostock/d3/wiki/SVG-Shapes#symbol) and adapted it to have a set of out-of-the-box symbol generators at `Plottable.SymbolGenerators.d3Symbol`.

Scatter plots default to using the D3 circle symbol generator, but the symbol generator can be configured through
`scatterPlot.project("symbol", symbolGenerator)`.  Thus, if you wanted to use triangle-up symbols, you can configure it like so `scatterPlot.project("symbol", Plottable.SymbolGenerators.d3Symbol("triangle-up"))`

### Symbols on `Legend`
Legends in Plottable used to render circles next to each of the entry texts.  Now they render Symbols as defined in the previous feature.  Appropriately, there is a getter/setter API for the `SymbolGenerator` on a `Legend` through `legend.symbolGenerator`.

Symbols on `Legend` are marked with the class `legend-symbol` if users want to style them.

### `generateProjectors` information hub on Plots
When a user passes projector information through `plot.project`, Plottable would store this projector information to render those attributes on the plot (along with defaults if those attributes have not been set).  As a result, we are using a similar function to `generateProjectors` as a hub of projector information to render our plots.

We felt that this information hub should be exposed to the user so that they know all the projector information going into the plot (the x/y pixel coordinates a datum point maps to on a line plot or the fill value without needing to inspect the corresponding svg element).

The signature is
`public generateProjectors(datasetKey: string): AttributeToAppliedProjector`

An `AttributeToAppliedProjector` is an object that acts as a map from attribute strings to a projector, which is a function that takes in a datum and an index that returns an arbitrary value.

As stated above, one usage of this is to retrieve the x/y coordinates on a line plot as the svg element itself reports this information in the svg path language... which is nontrivial to parse for points.  Instead you could use

```
var projectors = linePlot.generateProjectors(datasetKey);
var xProjector = projectors["x"];
var yProjector = projectors["y"];
linePlotData.forEach(function(linePlotDatum, index) {
  console.log(xProjector(linePlotDatum, index));
  console.log(yProjector(linePlotDatum, index));
}
```

You can also retrieve other visual attributes like the width on a bar plot in the same fashion.

This function should be mostly helpful if you want to know the shape information of the corresponding datum visual entity.

### `content()` accessor
`Component`s now have a `content()` call to retrieve the `D3.Selection` that they draw in, in the event that users want to use D3 to manipulate elements the `Component` has drawn.

### `Legend`s no longer apply CSS classes based on entry names
`Legend`s no longer apply the name of the entry as a CSS class to the entry's `<g>`. To restore this behavior, add the following code:
```Javascript
legend.content().selectAll("." + Plottable.Component.Legend.LEGEND_ENTRY_CLASS)
                .each(function(d) {
                  d3.select(this).classed(mySanitizingFunction(d), true);
                });
```
This allows users to specify their preferred CSS sanitizing function (for removing spaces from the applied names, for example).

### `background-fill` on `Component`s
`Component`s now feature a `<rect>` in their background container that allows their background to be colored. For example, this CSS
```CSS
.plottable .plot .background-fill {
  fill: pink;
}
```
Will color the background of all `Plot`s pink:
![screen shot 2015-03-12 at 8 47 36 pm](https://cloud.githubusercontent.com/assets/1440449/6632762/139bc420-c8f9-11e4-8bd5-19a1b0ab7fa1.png)

If multiple `Plot`s are in a `Group`, a more specific rule needs to be used to color only the `background-fill` of the `Group`:
```CSS
.plottable .group > .background-container background-fill {
  fill: pink;
}
```

## Bugfixes

## API-Breaking Changes

* `Scale.Ordinal` has been refactored to `Scale.Category` because its function deviates from the vanilla D3 ordinal scale ([#1210](https://github.com/palantir/plottable/issues/1210))

* The animators on `Plot.Scatter` have been renamed from "circles"/"circles-reset" to "symbols"/"symbols-reset" as `Plot.Scatter` now renders symbols not circles.

## Other notes

* We upgraded our version of D3 to v3.5.5.

## Upgrade Instructions

## Future Changes

### Release Song
