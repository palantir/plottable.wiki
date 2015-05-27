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
* `domainKeys` now `public`
* The three methods remaining, with their signatures are
** `computeStackOffsets(datasets: Dataset[], keyAccessor: Accessor<any>, valueAccessor: Accessor<number>)`
** `computeStackExtent(datasets: Dataset[], keyAccessor: Accessor<any>, valueAccessor: Accessor<number>, stackOffsets: Utils.Map<Dataset, D3.Map<number>>, filter: Accessor<boolean>)`
** `domainKeys(datasets: Dataset[], keyAccessor: Accessor<any>)`