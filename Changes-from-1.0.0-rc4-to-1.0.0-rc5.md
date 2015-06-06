# API Changes
## `baselineValue()` on `Plots.Bar()`
`baselineValue()` now operates on `X|Y`, instead of `number`:
```Typescript
/**
 * Gets the baseline value.
 * The baseline is the line that the bars are drawn from.
 *
 * @returns {X|Y}
 */
baselineValue(): X | Y;
/**
 * Sets the baseline value.
 * The baseline is the line that the bars are drawn from.
 *
 * @param {X|Y} value
 * @returns {Bar} The calling Bar Plot.
 */
baselineValue(value: X | Y): Bar<X, Y>;
```
Whether `X` or `Y` is appropriate depends on the orientation of the `Plots.Bar`.

## `PaddingExceptionsProvider`
Now takes a `QuantitativeScale`, instead of an ordinary `Scale`:
```Typescript
export interface PaddingExceptionsProvider<D> {
  (scale: QuantitativeScale<D>): D[];
}
```

## Method renames
### `Plot`
`animate()` --> `animated()`

`animated()` now also functions as a getter when invoked with no arguments.

### `QuantitativeScale`
`getDefaultTicks()` --> `defaultTicks()`

### `Animator`
`getTiming()` --> `totalTime()`

### `Dispatchers.Mouse`
`getLastMousePosition()` --> `lastMousePosition()`

### `Drawer`
- `_getRenderArea()` --> `renderArea()`
- `setup(Selection)` -> `renderArea(Selection)`
- `_getSelector()` --> `selector()`
- `_getSelection()` --> `selectionForIndex()`

## `Plottable.Utils` refactor
Split `utils.ts` (`Plottable.Utils.Methods`) into multiple modules (and adequate files). As a result, the module hierarchy (and sometimes the name of the method itself) has changed:

```
Utils.Methods.inRange()           -> Utils.Math.inRange();
Utils.Methods.clamp()             -> Utils.Math.clamp();
Utils.Methods.max()               -> Utils.Math.max();
Utils.Methods.min()               -> Utils.Math.min();
Utils.Methods.isNaN()             -> Utils.Math.isNaN();
Utils.Methods.isValidNumber()     -> Utils.Math.isValidNumber();
Utils.Methods.range()             -> Utils.Math.range();
Utils.Methods.distanceSquared()   -> Utils.Math.distanceSquared();

Utils.Methods.addArrays()         -> Utils.Array.add();
Utils.Methods.uniq()              -> Utils.Array.uniq();
Utils.Methods.createFilledArray() -> Utils.Array.createFilledArray();
Utils.Methods.flatten()           -> Utils.Array.flatten();
Utils.Methods.arrayEq()           -> DELETED

Utils.Methods.copyMap()           -> Utils.Window.copyObject();
Utils.Methods.populateMap()       -> DELETED

Utils.Methods.warn()              -> Utils.Window.warn();
Utils.Methods.setTimeout()        -> Utils.Window.setTimeout();
Utils.Methods.objEq()             -> DELETED
Utils.Methods.isIE()              -> DELETED
Utils.Methods.parseRange()        -> DELETED

Utils.Methods.colorTest()         -> Utils.Color.colorTest();
Utils.Methods.lightenColor()      -> Utils.Color.lightenColor();

Utils.Methods.intersectsBBox()    -> Utils.DOM.intersectsBBox();
```

# Bugfixes
* `Plot.Area` now cleans up correctly when `Dataset`s are removed.
* `QuantitativeScale` now ignores `string`s and other invalid values when computing the extents, rather than choking on them.