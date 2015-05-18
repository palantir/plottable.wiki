This page tracks changes that have been made on the [`apiRefactor`](https://github.com/palantir/plottable/tree/apiRefactor) branch.

# Module Renames
The following modules have been renamed:
* `Component` -> `Components`
* `Plot` -> `Plots`
* `Drawer` -> `Drawers`
* `Scale` -> `Scales`
* `Animator` -> `Animators`
* `Axis` -> `Axes`
* `Dispatcher` -> `Dispatchers`
* `Interaction` -> `Interactions`
* `_Util` -> `Utils`

# Abstract Classes Renamed
Abstract classes been moved up a level and "Abstract" removed from their names:
* `Plottable.Components.AbstractComponent` -> `Plottable.Component`
* `Plottable.Plots.AbstractPlot` -> `Plottable.Plot`
* `Plottable.Plots.AbstractXYPlot` -> `Plottable.XYPlot`
* `Plottable.Drawers.AbstractDrawer` -> `Plottable.Drawer`
* `Plottable.Scales.AbstractScale` -> `Plottable.Scale`
* `Plottable.Scales.AbstractQuantitative` -> `Plottable.QuantitativeScale`
* `Plottable.Components.AbstractComponentContainer` -> `Plottable.ComponentContainer`
* `Plottable.Dispatchers.AbstractDispatcher` -> `Plottable.Dispatcher`
* `Plottable.Interactions.AbstractInteraction` -> `Plottable.Interaction`

# Types
* `_SpaceRequest` -> `SpaceRequest`. The signature of this type has also changed:
```Typescript
type SpaceRequest = {
  minWidth: number;
  minHeight: number;
}
```
* `SelectionArea` type has been removed.
* `_Accessor` --> `Accessor` and now takes a generic. The signature has also changed:
```Typescript
interface Accessor<T> {
  (datum: any, index: number, dataset: Dataset, plotMetadata: Plots.PlotMetadata): T;
}
```

# Individual Classes
## `Component`
* `above()` removed.
* `_anchor()` -> `anchor()`
* `below()` removed.
* `_computeLayout()` -> `computeLayout()`
* `computeLayout()` now has the following signature:
```Typescript
computeLayout(origin?: Point, availableWidth?: number, availableHeight?: number);
```
* `public _doRender()` -> `protected _render()`
* `_render()` -> `render(immediately: boolean)`
* `_render()` -> `public renderImmediately()`
* `render(immediately: boolean)` -> `render()`
* `renderImmediately()` now returns `this`
* `remove()` -> `destroy()`
* `_requestedSpace()` -> `requestedSpace()`
* `_isFixedWidth()` -> `fixedWidth()`
* `_isFixedHeight()` -> `fixedHeight()`
* `xAlign()` and `yAlign()` now function as getters.
* `xAlign() / yAlign()` -> `xAlignment() / yAlignment()`
* added `onAnchor(ComponentCallback)`/`offAnchor(ComponentCallback)`
* added `onDetach(ComponentCallback)`/`offDetach(ComponentCallback)`
* `hitBox()` removed.

## `Group`
* `.addComponent(Component, boolean)` -> `append(Component)`
* Added `has(Component)`.
* `removeComponent(component)` -> `remove(component)`

## `Dispatcher`s
* `onEvent(key, callback)` -> `onEvent(callback)`
* `onEvent(key, null)` -> `offEvent(callback)` to remove `callback`

## `Plot`s
* `datasetOrder()` has been removed.
* `datasets()` can be used to set order of `Dataset`s.
* `addDataset()` and `removeDataset()` now only accept `Dataset`s.
* `getAllSelections` and `getAllPlotData` now take in `Dataset[]`.
* `_Accessor`s now take in the `Dataset` instead of the metadata from that `Dataset`:
```Typescript
(datum: any, index: number, dataset: Dataset, m: PlotMetadata) => any
```
* `project()` has been removed in favor of property setters; see below for more details.
* `attr()` now does no magic; any attributes set using `attr()` will be applied directly to the DOM.

### `XYPlot`s
* `x(accessor, scale)` is now used to set the `x` property.
* `y(accessor, scale)` is now used to set the `y` property.

### `Plots.Area`
* `y0(accessor, scale)` is now used to set the `y0` property.

### `Plots.Bar`
`barLabelFormatter()` -> `labelFormatter()`
`barLabelsEnabled()` -> `labelsEnabled()`

### `Plots.Grid`
* Constructor no longer takes in a `Scales.Color`
* `x2(accessor, scale)` is now used to set the `x2` property.
* `y2(accessor, scale)` is now used to set the `y2` property.

### `Plots.Scatter`
* `size(accessor, scale)` is now used to set the size of symbols.
* `symbol(accessor)` is now used to set the symbol type.

## `Scale`s
* Instead of registering extents, added the following methods:
  * `public addExtentsProvider(provider: Scales.ExtentsProvider<D>)`
  * `public removeExtentsProvider(provider: Scales.ExtentsProvider<D>)`
An `ExtentsProvider` is a function that supplies an array of extents to a `Scale`:
```Typescript
export interface ExtentsProvider<D> {
  (scale: Scale<D, any>): D[][];
}
```
* `copy` endpoint has been removed

### `Scales.Log`
* Has been completely deleted

### QuantitativeScale
* `clamp()` removed
* `interpolate()` removed
* `numTicks()` removed
* `rangeRound()` removed

## `Table`
* `addComponent(row, col, component)` -> `add(component, row, col)`
* `_removeComponent(component)` -> `remove(component)`
* The type `_IterateLayoutResult` was incorrectly exposed.  Hidden now.
* `colWeight()` -> `columnWeight()`
* `rowWeight()` and `columnWeight()` also function as getters
* `padding()` has been split up into `rowPadding()` and `columnPadding()`
* `rowPadding()` and `columnPadding()` also function as getters

## `Labels`
* `Plottable.Components.TitleLabel` has been deleted but the css class is maintained in `Plottable.Components.Label.TITLE_LABEL_CLASS`
* `Plottable.Components.AxisLabel` has been deleted but the css class is maintained in `Plottable.Components.Label.AXIS_LABEL_CLASS`
* `orient()` -> `orientation()`

## `Axis`
* `orient()` -> `orientation()`
* Now are generic typed to the domain type of the input scale