# API Changes
## `Plots`
* `generateProjectors()` has been removed.

## `Plots.Bar`
* The third argument has been removed, thus having `Plots.Bar` defaulting to a vertical orientation.  The orientation can be changed to horizontal through
```typescript
barPlot.orientation(Plottable.Orientation.HORIZONTAL);
```
## `Legend`
* `.sortFunction()` -> `.comparator()`

## `Accessor`
* The signature for an `Accessor` has been changed to not include the `PlotMetadata` as an argument.

# Deletions

* `Plottable.Core.Colors` has been deleted.
