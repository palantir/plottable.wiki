# API Changes
## `Plots`
* `generateProjectors()` has been removed.

## `Plots.Bar`
The orientation of `Plots.Bar` is now set as follows:
```Typescript
new Plots.Bar(xScale, yScale, Plots.Bar.ORIENTATION_VERTICAL);
new Plots.Bar(xScale, yScale, Plots.Bar.ORIENTATION_HORIZONTAL);
```

## `Legend`
* `.sortFunction()` -> `.comparator()`

## `Accessor`
* The signature for an `Accessor` has been changed to not include the `PlotMetadata` as an argument.

## `Label`
* `orientation(orientation: string)` is now `angle(angle: number)`
* Angle can be set in the constructor:
```typescript
Plottable.Label(displayText = "", angle = 0)
```

# Deletions

* `Plottable.Core.Colors` has been deleted.
