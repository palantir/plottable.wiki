# d3.d.ts update
DefinitelyTyped has [accepted](https://github.com/borisyankov/DefinitelyTyped/pull/4531) our corrections to the d3.d.ts file, so `tsd` can again be used to update definitions.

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
Since `dataset` and `index` didn't make much sense for a general `Component`, they've been moved into the `PlotEntity` subtype. `Plot` calls that previously returned `Entity` or `Entity[]` now return `PlotEntity` and `PlotEntity[]`.

## `Legend`
* `scale()` --> `colorScale()`
* `entitiesAt()` replaces `getEntry()` and returns `Entity<Legend>[]`.

## `Scales.ModifiedLog`
* The `showIntermediateTicks()` endpoint has been removed. To exercise more control over which ticks are displayed, assign a custom `TickGenerator` to the `Scale`.

## `Animators.Rect` / `Animators.MovingRect`
* `Animators.Rect` and `Animators.MovingRect` have been removed, since they weren't being used.

## `SymbolFactories`
* The type `StringAccessor` has been removed, since it wasn't being used.

## `Component`
* The `_element` instance variable has been made `private` (previously `protected`).
* The `_content` instance variable has been made `private` (previously `protected`). The content-`Selection` can still be accessed with `content()`.

## `Plot`
* The `_datasetToDrawer` instance variable has been made `private` (previously `protected`).
* The `_attrBindings` instance variable has been made `private` (previously `protected`).
* The `_attrExtents` instance variable has been made `private` (previously `protected`).

## `Plots.Bar`
* The `_DEFAULT_WIDTH` static variable has been removed.
* `labelFormatter()` --> `labelsFormatter()`

## `Plots.StackedArea`
* The `_wholeDatumAttributes` `protected` function has been removed, as it was not being used.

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