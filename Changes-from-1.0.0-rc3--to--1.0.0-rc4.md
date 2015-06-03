# API Changes

## `Axes.Category`
* Constructor no longer defaults to "bottom" for the orientation

## `Drawer`
* `Plottable.Drawers.AbstractDrawer` has been renamed to `Plottable.Drawer`
* The `setClass()` endpoint has been removed.

## `Drawers.Element`
* The `svgElement()` endpoint has been removed.

## `Drawers.Rectangle`
* `Drawers.Rect` has been renamed to `Drawers.Rectangle`.

## `Plots.Bar`
* The `barAlignment()` endpoint has been removed. The original goal for that API point was to allow for histogram-like visualizations, but having a proper `Histogram` class would be a better way of supporting that goal.
* `orientation()` can be used to get the current orientation of the `Plots.Bar` (`"vertical"` or `"horizontal"`).
* `baseline()` has been renamed to `baselineValue()`, which more accurately reflects what the method does.

## `QuantitativeScale` padding exceptions and included values
* First, these no longer take keys as parameters.
- refactored `addPaddingException(key: any, exception: D)` -> `addPaddingExceptionsProvider(provider: Scales.PaddingExceptionsProvider<D>)`
- refactored `removePaddingException(key: any)` -> `removePaddingExceptionsProvider(provider: Scales.PaddingExceptionsProvider<D>)`
- removed `addIncludedValue(key: any, value: D) `
- removed `removeIncludedValue(key: any, value: D) `
- renamed `addExtentsProvider(provider: Scales.ExtentsProvider<D>)` -> `addIncludedValuesProvider(provider: Scales.IncludedValuesProvider<D>)`
- renamed `removeExtentsProvider(provider: Scales.ExtentsProvider<D>)` -> `removeIncludedValuesProvider(provider: Scales.IncludedValuesProvider<D>)`
- Documentation for methods and interfaces
- Unit tests for `addPaddingExceptionsProvider`

## `XYPlot`
* `autorange()` now functions as a getter, returning the current autorange mode (`"x"`/`"y"`/`"none"`).

## Type renames
* `_Projector` -> `Projector`
* `_Projection` removed, since is has been superseded by `Plots.AccessorScaleBinding<any, any>`