# v0.47.0

## Features

### Exclude argument in `getAllSelections()`
The signature of `plot.getAllSelections()` has been augmented to
```
public getAllSelections(datasetKeys?: string | string[], exclude = false): D3.Selection
```

The addition is the optional `exclude` argument that is defaulted to false.  If `exclude` is set to true, then all the datasets on the plot will be queried excluding the ones specified by the `datasetKeys` argument.

### `getAllPlotData()`
Using the un-augmented signature of `plot.getAllSelections()`, `plot.getAllPlotData()` returns back a `PlotData` object containing all of the data, pixelPoints, and the selections for the specified dataset(s).

## Bugfixes

## API-Breaking Changes

* `Scale.Ordinal` has been refactored to `Scale.Category` because its function deviates from the vanilla D3 ordinal scale ([#1210](https://github.com/palantir/plottable/issues/1210))

## Other notes

* We upgraded our version of D3 to v3.5.5.

## Upgrade Instructions

## Future Changes

### Release Song
