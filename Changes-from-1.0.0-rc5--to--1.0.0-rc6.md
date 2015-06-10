# d3.d.ts update
DefinitelyTyped has [accepted](https://github.com/borisyankov/DefinitelyTyped/pull/4531) our corrections to the d3.d.ts file, so `tsd` can again be used to update definitions. It is no longer necessary to use the copy of d3.d.ts from the Plottable repository.

# API Changes
## Generalized `Entity`
`Entity` is now generic on the `Component` type:
```Typescript
export interface Entity<C extends Component> {
  datum: any;
  position: Point;
  selection: d3.Selection<any>;
  component: C;
}
```
And `Plots.PlotEntity` extends `Entity`:
```Typescript
interface PlotEntity extends Entity<Plot> {
  dataset: Dataset;
  index: number;
  component: Plot;
}
```
Changes:
* `dataset` moved to `PlotEntity`, since currently only `Plot`s have `Dataset`s.
* `index` was intended to work with `dataset`, and so has also been moved to `PlotEntity`.

`Plot` calls that previously returned `Entity` or `Entity[]` now return `PlotEntity` and `PlotEntity[]`.

## `Legend`
* `scale()` --> `colorScale()`
* `entitiesAt()` replaces `getEntry()` and returns `Entity<Legend>[]`.

## `Scales.ModifiedLog`
* The `showIntermediateTicks()` endpoint has been removed. To exercise more control over which ticks are displayed, assign a custom `TickGenerator` to the `Scale`.

## `Animators.Rect` / `Animators.MovingRect`
* `Animators.Rect` and `Animators.MovingRect` have been removed. Their logic was very specific towards the use case in `Plots.Bar`, which now uses a properly configured `Animators.Base` instead.  If you are interested in the animation logic used in those animators, please contact us.

## `SymbolFactories`
* The type `StringAccessor` has been removed, as there are no Plottable API points that use it.

## `Component`
* The `_element` instance variable has been made `private` (previously `protected`). Operating directly on this `Selection` is an error -- use `foreground()`, `content()`, or `background()` instead, as appropriate.
* The `_content` instance variable has been made `private` (previously `protected`). The content-`Selection` can still be accessed with `content()`.

## `Plot`
* The `_datasetToDrawer` instance variable has been made `private` (previously `protected`).
* The `_attrBindings` instance variable has been made `private` (previously `protected`). Use `attr()` to retrive the `AccessorScaleBinding` instead.
* The `_attrExtents` instance variable has been made `private` (previously `protected`).

## `Plots.Bar`
* The `protected static` `_DEFAULT_WIDTH` variable has been removed, since it no longer served a purpose inside `Plots.Bar` or its subclasses.
* `labelFormatter()` --> `labelsFormatter()`

## `Plots.StackedArea`
* The `protected` method `_wholeDatumAttributes()` has been removed. Previously this was the list of attributes:
```Typescript
["x", "y", "defined", "d"]
```

## `Animators.Base`
A number of renames for clarity:
- `delay()` -> `startDelay()`
- `duration()` -> `stepDuration()`
- `maxIterativeDelay` -> `iterativeDelay()`
- `maxTotalDuration()` now defaults to `Infinity`. The maximum total duration of animations on `Plot`s remains at the old default of 600ms.
- `DEFAULT_DELAY_MILLISECONDS` -> `DEFAULT_START_DELAY_MILLISECONDS`
- `DEFAULT_DURATION_MILLISECONDS` -> `DEFAULT_STEP_DURATION_MILLISECONDS`
- `DEFAULT_MAX_ITERATIVE_DELAY_MILLISECONDS` -> `DEFAULT_ITERATIVE_DELAY_MILLISECONDS`

## `Drawer`s
* added `totalTime()`, which returns the total time that would be spent drawing (in milliseconds).
* `draw()` now returns the calling `Drawer`, instead of the total time that would be spent drawing.

# UMD
Plottable now uses the [Universal Module Definition](https://github.com/umdjs/umd/) API, so it should work with AMD and CommonJS.