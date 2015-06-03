# D3 definitions file update
This release candidate uses a new version of **d3.d.ts**. When upgrading, is important to use [the version in the Plottable repository](https://github.com/palantir/plottable/blob/ed7cb85a44418f6dda55d254542da3b4c05c7425/typings/d3/d3.d.ts), because it contains fixes for the latest version of the D3 definitions file that are [in the process of making it to DefinitelyTyped](https://github.com/borisyankov/DefinitelyTyped/pull/4531).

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

## `Scale`
`addExtentsProvider()` and `removeExtentsProvider()` have been removed, along with the `ExtentsProvider` type. Instead, the following methods have been added:
```Typescript
addIncludedValuesProvider(provider: Scales.IncludedValuesProvider<D>): Scale<D, R>;
removeIncludedValuesProvider(provider: Scales.IncludedValuesProvider<D>): Scale<D, R>;
```
These methods take an `IncludedValuesProvider`:
```Typescript
interface IncludedValuesProvider<D> {
    (scale: Scale<D, any>): D[];
}
```
An `IncludedValuesProvider` is a function that returns an array of domain values. Those values will be included in the domain of the `Scale` when it `autoDomain()`s.

## `QuantitativeScale`
* `addIncludedValue()` and `removeIncludedValue()` have been removed in favor of `addIncludedValuesProvider()` and `removeIncludedValuesProvider()`, listed above.
* A similar structure has been adopted for padding exceptions:
```Typescript
addPaddingExceptionsProvider(provider: Scales.PaddingExceptionsProvider<D>): QuantitativeScale<D>;
removePaddingExceptionsProvider(provider: Scales.PaddingExceptionsProvider<D>): QuantitativeScale<D>;
```
These methods take a `PaddingExceptionsProvider`:
```Typescript
interface PaddingExceptionsProvider<D> {
  (scale: Scale<D, any>): D[];
}
```
A `PaddingExceptionsProvider` is a function that returns an array of domain values. If any of those values are either end of the domain computed when `autoDomain()`-ing, that end of the domain will not be padded.

## `XYPlot`
* `autorange()` now functions as a getter, returning the current autorange mode (`"x"`/`"y"`/`"none"`).

## Type renames
* `_Projector` -> `Projector`
* `_Projection` removed, since is has been superseded by `Plots.AccessorScaleBinding<any, any>`