# API Changes

## `Axes.Category`
* Constructor no longer defaults to "bottom" for the orientation

## `Drawer`
* `Plottable.Drawers.AbstractDrawer` has been renamed to `Plottable.Drawer`
* The `setClass()` endpoint has been removed.

## `Drawers.Element`
* The `svgElement()` endpoint has been removed.

## `Plots.Bar`
* `orientation()` can be used to get the current orientation of the `Plots.Bar` (`"vertical"` or `"horizontal"`).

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

## Simple renames
* `Plots.Bar.baseline()` -> `Plots.Bar.baselineValue()`
* Type `_Projector` -> type `Projector`
* Type `_Projection` -> type `Plots.AccessorScaleBinding<any, any>`