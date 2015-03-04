# v0.47.0

## Features

### Exclude argument in `getAllSelections()`
The signature of `plot.getAllSelections()` has been augmented to
```
public getAllSelections(datasetKeys?: string | string[], exclude = false): D3.Selection
```

The addition is the optional `exclude` argument that is defaulted to false.  If `exclude` is set to true, then all the datasets on the plot will be queried excluding the ones specified by the `datasetKeys` argument.

## Bugfixes

## API-Breaking Changes

## Other notes

## Upgrade Instructions

## Future Changes

### Release Song
