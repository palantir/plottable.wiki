# v0.48.0

## Features

### Exclude argument in `getAllSelections()`
The signature of `plot.getAllSelections()` has been augmented to
```
public getAllSelections(datasetKeys?: string | string[], exclude = false): D3.Selection
```

The addition is the optional `exclude` argument that is defaulted to false.  If `exclude` is set to true, then all the datasets on the plot will be queried excluding the ones specified by the `datasetKeys` argument.

### `getAllPlotData()`
Using the un-augmented signature of `plot.getAllSelections()`, `plot.getAllPlotData()` returns back a `PlotData` object containing all of the data, pixelPoints, and the selections for the specified dataset(s).

### Symbols on `Plot.Scatter`
Scatter plots in Plottable used to render circle elements when plotting the data points.  Now they render path elements, which are known as Symbols in Plottable.  These Symbols are created by using a `SymbolGenerator` that is passed into the plot.

A `SymbolGenerator` is a function that takes in a datum and an index as arguments and returns a string expressed in the svg path language under the assumption that the resulting path resides within a 100-by-100 pixel square.

In accordance, we have taken D3's Symbol Generator (https://github.com/mbostock/d3/wiki/SVG-Shapes#symbol) and adapted it to have a set of out-of-the-box symbol generators at `Plottable.SymbolGenerators.d3Symbol`.

Scatter plots default to using the D3 circle symbol generator, but the symbol generator can be configured through
`scatterPlot.project("symbol", symbolGenerator)`.  Thus, if you wanted to use triangle-up symbols, you can configure it like so `scatterPlot.project("symbol", Plottable.SymbolGenerators.d3Symbol("triangle-up"))`

### Symbols on `Legend`
Legends in Plottable used to render circles next to each of the entry texts.  Now they render Symbols as defined in the previous feature.  Appropriately, there is a getter/setter API for the `SymbolGenerator` on a `Legend`.

The getter is `public symbolGenerator(): SymbolGenerator`,

and the setter is `public symbolGenerator(symbolGenerator: SymbolGenerator): Legend`

as common of Plottable getter/setter endpoints.

## Bugfixes

## API-Breaking Changes

* `Scale.Ordinal` has been refactored to `Scale.Category` because its function deviates from the vanilla D3 ordinal scale ([#1210](https://github.com/palantir/plottable/issues/1210))

* The animators on `Plot.Scatter` have been renamed from "circles"/"circles-reset" to "symbols"/"symbols-reset" as `Plot.Scatter` now renders symbols not circles.

### `content()` accessor
`Component`s now have a `content()` call to retrieve the `D3.Selection` that they draw in, in the event that users want to use D3 to manipulate elements the `Component` has drawn.

## Other notes

* We upgraded our version of D3 to v3.5.5.

## Upgrade Instructions

## Future Changes

### Release Song
