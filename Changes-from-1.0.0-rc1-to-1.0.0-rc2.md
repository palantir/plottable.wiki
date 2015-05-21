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

## `Label`
* `orientation(orientation: string)` is now `angle(angle: number)`
* Orientation has been removed from the constructor, resulting in the following signature (default angle is 0)
```typescript
Plottable.Label(displayText = "")
```

# Deletions

* `Plottable.Core.Colors` has been deleted.
