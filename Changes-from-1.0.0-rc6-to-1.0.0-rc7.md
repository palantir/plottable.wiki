# UMD
If a module loader is used to load Plottable, it will no longer export a global variable `Plottable`. Previously `Plottable` would be attached to the `window` whether or not a module loader was used, polluting the global namespace.

# API Changes

## Type renames
- `Animators.Plot` (interface) -> `Animator` (interface)

## `Axes`
- `Axis.gutter()` -> `Axis.margin()`
- The `constructor` no longer takes in a `Formatter`:
```Typescript
constructor(scale: Scale<D, number>, orientation: string);
```
To specify the `Formatter`, use the `formatter()` method after construction.

## `Component`
* `protected _getSize()` --> `protected _sizeFromOffer()`
* `classed()` has been split into three methods:
```Typescript
/**
 * Checks if the Component has a given CSS class.
 *
 * @param {string} cssClass The CSS class to check for.
 */
hasClass(cssClass: string): boolean;
/**
 * Adds a given CSS class to the Component.
 *
 * @param {string} cssClass The CSS class to add.
 * @returns {Component} The calling Component.
 */
addClass(cssClass: string): Component;
/**
 * Removes a given CSS class from the Component.
 *
 * @param {string} cssClass The CSS class to remove.
 * @returns {Component} The calling Component.
 */
removeClass(cssClass: string): Component;
```
While this is a departure from the D3 signature, separate methods should cut down on confusion and mistakes, particularly the case where a user attempts to set a class using `classed(classname)` without the `boolean`.

## `Legend`
* `symbolFactoryAccessor()` --> `symbol()`

## `Utils.DOM`
- `getBBox()` -> `elementBBox()`
- `getElementWidth()` -> `elementWidth()`
- `getElementHeight()` -> `elementHeight()`
- `getBoundingSVG()` -> `boundingSVG()`
- `getUniqueClipPathId()` -> `generateUniqueClipPathId()`
- `getSVGPixelWidth()` -> REMOVED
- `getParsedStyleValue()` -> REMOVED 
- `isSelectionRemovedFromSVG()` -> REMOVED
If you were using the removed methods, please contact us.

## `Utils.Formatter`
* `timeIntervalToD3Time` moved to `Scales.Time`.

## `Utils.Stacking`
`Utils.Stacked` has been renamed to `Utils.Stacking`.
- `StackedDatum` type no longer includes the key.
- The new type `StackingResult`:
```Typescript
export type StackingResult = Utils.Map<Dataset, Utils.Map<string, StackedDatum>>;
```
- `computeStackOffsets()` -> `stack()` The signature has also changed to:
```Typescript
stack(datasets: Dataset[], keyAccessor: Accessor<any>, valueAccessor: Accessor<number>): StackingResult
```
- `computeStackExtent()` -> `stackedExtent()`. The signature has also changed to:
```Typescript
stackedExtent(stackingResult: StackingResult, keyAccessor: Accessor<any>, filter: Accessor<boolean>)
```
- `domainKeys()` -> DELETED (privatized) 

## `Utils.Window`
- `copyObject()` removed.

## `Animators.Easing`
* `Animators.Base` has been renamed to `Animators.Easing`.
* `iterativeDelay()` -> `stepDelay()`
* `easing()` -> `easingMode()`
* `static` fields `DEFAULT_START_DELAY_MILLISECONDS`, `DEFAULT_STEP_DURATION_MILLISECONDS`, `DEFAULT_ITERATIVE_DELAY_MILLISECONDS`, `DEFAULT_MAX_TOTAL_DURATION_MILLISECONDS`, and `DEFAULT_EASING` have been removed. The default values can be queried by creating a new `Animators.Easing` and calling the appropriate getters.

## `Drawer`s
* `Drawers.Element`'s logic has been moved up to the base `Drawer` class.
* `Drawers.Area` no longer extends `Drawers.Line`.

## `Interactions.Drag`
* `constrainToComponent()` --> `constrainedToComponent()`

## `Plot`
* `getAllSelections()` --> `selections()`

## `XYPlot`
* `autorange()` --> `autorangeMode()` to more accurately reflect the functionality of this API point.

## `Plots.Bar`
* `labelsFormatter()` --> `labelFormatter()` (revert to previous name)

## `Scales.InterpolatedColor`
- `colorRange()` -> `range()`
* The `constructor` no longer takes in the color range, bringing it more in line with the constructor on `Scales.Color`:
```Typescript
constructor(scaleType?: string);
```
To set the color range, call `range()` after construction.

## `RenderController`
* `setRenderPolicy()` --> `renderPolicy()`, and now also functions as a getter.