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