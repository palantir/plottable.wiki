# API Changes

## `public _methodNameHere` methods
The following public underscored methods (a.k.a. package protected) have been changed:
- `getAnimator()` on `StackedAreaPlot` is now `protected` (inline with all the classes in the inheritance tree)
- `_timeoutMsec` on the `rendererPolicy` is now `private`
- `_autoDomainIfAutomaticMode()` on the `QuantitativeScale` is now `protected`

## `Label` constructor takes angle
The `Label` angle can now be set in the constructor:
```Typescript
var label = new Plottable.Components.Label("My Label", 0);
```
Valid angles are -90, 0 (horizontal), and 90.

## `Plots.Rectangle`
* `Plots.Grid` has been removed. Its functionality has been folded into `Plots.Rectangle`
* `Plots.Rectangle` takes in four main data endpoints: `.x()`, `.x2()`, `.y()`, `.y2()`

## `Utils.Stacked` 
Class has been simplified as much as possible and is now more intuitive to use
* Renamed `Plottable.StackedPlotUtils` -> `Plottable.Utils.Stacked`
* Documentation added
* `keyAccessor()` method removed as it was implementing plot logic
* `valueAccessor()` method removed as it was implementing plot logic
* `checkSameDomainForStacks()` moved to the `Plots.StackedArea` as it was only used there
* `domainKeys()` now `public`
* The three methods remaining: `computeStackOffsets()`, `computeStackExtent()`, `domainKeys()`

## `Axes.Numeric`
* `showEndTickLabel()` has been removed.  The function in its current state did not do anything and it did not seem to be tested at all, meaning that it looks like dead functionality.

## `Drawers.AbstractDrawer`
* Constructor takes in a `Dataset` instead of a `string` key
* `_getPixelPoint()` has been removed

## `Drawers.Rect`
* `drawText()` has been removed
* `removeLabels()` has been removed
* `_getIfLabelsTooWide()` has been removed

## Cleaning up CSS files
Some unused CSS classes have been removed from **plottable.css**. Changes can be seen [here](https://github.com/palantir/plottable/pull/2160/files).

## Retrieve internal `Drag` `Interaction` from `DragBoxLayer`
* `dragInteraction()` can be used to retrieve the internal `Drag` `Interaction` from `DragBoxLayer`. One possible use of this feature is to disable drag functionality temporarily:
```Typescript
dragBoxLayer.dragInteraction().detachFrom(dragBoxLayer); // disable
dragBoxLayer.dragInteraction().attachTo(dragBoxLayer); // enable
```

## `Plot`s
* `getAllSelections()` no longer takes in a boolean `exclude` parameter as an the second parameter.  If users want to use the previous functionality, they will need to filter the datasets out prior to the call as below
```typescript
var datasetsToExclude = ...
var datasetExclusionFilter = function(dataset) { return datasetsToExclude.indexOf(dataset) === -1; }
var unexcludedDatasets = plot.datasets().filter(datasetExclusionFilter);
plot.getAllSelections(unexcludedDatasets);
```