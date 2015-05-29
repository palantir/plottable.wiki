# API Changes

## `public _methodNameHere` methods
The following public underscored methods (a.k.a. package protected) have been changed:
- `getAnimator()` on `StackedAreaPlot` is now `protected` (inline with all the classes in the inheritance tree)
- `_timeoutMsec` on `RendererPolicies.Timeout` is now `private`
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

## Plots now no longer require Scales to be passed in the constructor
Previously:
```typescript
var plot = new Plottable.Plots.Bar(xScale, yScale);
``` 
Now:
```typescript
var plot = new Plottable.Plots.Bar();
```

The new signatures should now be 
* `new Plottable.Plot()`
* `new Plottable.XYPlot<type, type>()`
* `new Plottable.Plots.Pie()` <- unchanged
* `new Plottable.Plots.Bar<type, type>(orientation?)`
* `new Plottable.Plots.StackedBar<type, type>(orientation?)`
* `new Plottable.Plots.ClusteredBar<type, type>(orientation?)`
* `new Plottable.Plots.Line<type>()`
* `new Plottable.Plots.Area<type>()`
* `new Plottable.Plots.StackedArea<type>()`
* `new Plottable.Plots.Rectangle<type, type>()`
* `new Plottable.Plots.Scatter<type, type>()`

The X and Y `Scale`s were already being passed in through `.x()`, `.y()`, so their inclusion in the constructor was redundant. Consequently, `Plot`s can no longer be rendered unless the property setters (`.x()`, `.y()`, etc) have been called beforehand.

Upgrade Regex
**FIND:** `(\.Plots\.[^\(]*\()[^,\)]*(, )?[^\),]*(, )*`
**REPLACE:** `$1`

In addition to this, the following method signatures have been changed to not require a `Scale` anymore. The `Scale` was redundant because it was already specified on the respective `.x()`, `.y()`
* `Plots.Area.y0(y0?: number | Accessor<number>): any`
* `Plots.Rectangle.x2(x2?: number | Accessor<number> | X | Accessor<X>): any`
* `Plots.Rectangle.y2(y2?: number | Accessor<number> | Y | Accessor<Y>): any` 


## `PlotData` --> `Entity`
The `PlotData` type has been removed. Methods that previously returned `PlotData` now use the `Entity` type:

```Typescript
export type Entity = {
  datum: any;
  index: number;
  dataset: Dataset;
  position: Point;
  selection: D3.Selection;
  plot: Plot;
}
```

Key differences:
* `Entity` corresponds to exactly one datum and its visual representation on the screen.
* The `Dataset` containing `datum`, as well as `datum`'s index in that `Dataset`, have been included.
* The originating `Plot` for the `Entity` is also included, which may be helpful if the `Entity` is saved off somewhere after it has been created.

## `RenderPolicy`
* `.setRenderPolicy()` no longer takes a `RenderPolicy`. The following stringy enums are available.
```Typescript
export module Policy {
    export var IMMEDIATE = "immediate";
    export var ANIMATION_FRAME = "animationframe";
    export var TIMEOUT = "timeout";
}
```

## `Animator`
* All plot `Animator`s now have keys of "main" and "reset" for the `Animator.Baseline()` and `Animator.Null()` states, respectively. 

## Method Renames
* `getAllPlotData()` --> `entities()`:
```Typescript
public entities(datasets = this.datasets()): Plots.Entity[];
```
* `getClosestPlotData()` --> `entityNearest()`:
```Typescript
public entityNearest(queryPoint: Point): Plots.Entity;
```

On `Plots.Bar`, `getBars()` has been split into:
```Typescript
public entitiesAt(p: Point): Entity[];
```
and
```Typescript
public entitiesIn(bounds: Bounds): Entity[];
public entitiesIn(xRange: Range, yRange: Range): Entity[];
```