# v0.49.0

## Features

### The new `Plot.Grid` built on `Plot.Rectangle`
`Plot.Rectangle` is a new type of plot that draws rectangles given values for `x1/x2` and `y1/y2`. We are going to be gradually migrating all rectangle-based plots to this; in the meantime, there probably won't be a need for you to use `Plot.Rectangle` directly unless you're doing some really crazy stuff (and if you are, we would love to hear about it!)

`Plot.Grid` has been rearchitected to leverage `Plot.Rectangle`. As a consequence, `Plot.Grid` can now be used on both `Category` and `Quantitative` scales. `Plot.Grid` is initialized with an xScale, a yScale, and a colorScale. Projections on `Plot.Grid` from various scales are as follows

* `Scale.Category` - In order to project data onto a `GridPlot` using a `Scale.Category`, we need to project the `x`/`y` attribute on the `xScale`/`yScale`.
* `Quantitative` `Scale`s - In order to project data onto a `GridPlot` using a `Quantitative` `Scale` (could include `Scale.Time`, `Scale.Linear`, `Scale.ModifiedLog`), you have to project the lower bound as `x/y` and the upper bound as `x2/y2`.

Existing instances of `Plot.Grid` should continue to work with no modification needed; this feature simply added more functionality to the existing API points.

Examples of `Plot.Grid` with (1) a `Scale.Time` on the X-axis and a `Scale.Linear` on the Y-axis and (2) a `Scale.Time` on the X-axis and a `Scale.Category` on the Y-axis can be found at the following link: http://jsfiddle.net/L861y4s1/1/

### `getClosestPlotData()` on `Plot`s

Similar to how `Plot`s have a `getAllPlotData` API, there is now a `getClosestPlotData()` API on `Plot`s.  The signature is
```typescript
public getAllPlotData(queryPoint: Point, withinDistance = Infinity, datasetKeys: string | string[] = this.datasetOrder())
```

As seen from the signature above, `getAllPlotData` takes in a `Point` to find the `PlotData` closest to that point within the `withinDistance` for all datasets listed in `datasetKeys`.

The calculation is done by looping through each of the `pixelPoint`s in `getAllPlotData` and finding the closest point and reporting the appropriate `selection` / `data` information under the given circumstances.

Note that this is done without regard of the shapes of the selections, so this calculation may be inaccurate if a user were to expect to query a `Plot.Bar` in regards to the rectangle shapes instead of the singular point on the rectangle.  As a first step and as well as because Plottable is not intended to be a graphics calculation library, Plottable will take the simpler approach of comparing simple points to calculate the information.  If users want to achieve a more accurate representation of `getClosestPlotData`, note that `getAllPlotData` has been implemented using only the public API, and that there is flexibility in using the `generateProjectors` API to figure out shape information.

### `Interaction.Pointer`
`Interaction.Pointer` has been added. This `Interaction` triggers callbacks when the user mouses into a `Component`, moves the mouse within the `Component`, or mouses out of the `Component`. Example usage:
```Javascript
var pointerInteraction = new Plottable.Interaction.Pointer();
pointerInteraction.onMouseMove(function(p) {
  // do something with the point p, maybe call getClosestPoint()
});
pointerInteraction.onMouseOut(function(p) {
  // some code that cleans up
});
plot.registerInteraction(pointerInteraction);
```

### `onWheel()` API on `Dispatcher.Mouse`
The `onWheel()` method has been added `Dispatcher.Mouse`. This method can be used to register callbacks to be called when the scroll-wheel on the mouse is activated. The signature is
```typescript
public onWheel(key: any, callback: MouseCallback): Dispatcher.Mouse
```
Wheel data can be retrieved from the `Event` passed to the `MouseCallback`.

## Bugfixes

* `Plot.Line` used to return a `<line>` selection per datum, even though the line is represented by the entire dataset.  Now there is only a `<line>` selection per `Dataset`.

## API-Breaking Changes

## Other notes

## Upgrade Instructions

## Future Changes

### Release Song