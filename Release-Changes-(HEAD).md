# v0.49.0

## Features

### The new `GridPlot` built on `RectanglePlot`

`RectanglePlot` is a new type of plot that was created for the sole purpose of drawing rectangles given values for `x1/x2` and `y1/y2`. We are going to be gradually migrating all rectangle-based plots to this; in the meantime, there probably won't be a need for you to use `RectanglePlot` directly unless you're doing some really crazy stuff (and if you are, we would love to hear about it!)

`GridPlot` is the first sort of plot that has been rearchitected to leverage `RectanglePlot`. As a consequence, `GridPlot` can now be used on both Category and Quantitative scales. `GridPlot` is initialized with an xScale, a yScale, and a colorScale. Projections on `GridPlot` from various scales are as follows

* `Scale.Category` - In order to project data onto a `GridPlot` using a `Scale.Category`, we need to project the `x`/`y` attribute on the `xScale`/`yScale`.
* `Quantitative` `Scale`s - In order to project data onto a `GridPlot` using a `Quantitative` `Scale` (could include `Scale.Time`, `Scale.Linear`, `Scale.ModifiedLog`), you have to project the lower bound as `x/y` and the upper bound as `x2/y2`.

Existing instances of `GridPlot` should continue to work with no modification needed; this feature simply added more functionality to the existing API points.

Examples of `GridPlot` with (1) a `TimeScale` on the X-axis and a `QuantitativeScale` on the X-axis and (2) a `TimeScale` on the X-axis and a `CategoryScale` on the Y-axis can be found at the following link: http://jsfiddle.net/L861y4s1/1/

### `getClosestPlotData()` on `Plot`s

Similar to how `Plot`s have a `getAllPlotData` API, there is now a `getClosestPlotData()` API on `Plot`s.  The signature is
```typescript
public getAllPlotData(queryPoint: Point, withinDistance = Infinity, datasetKeys: string | string[] = this.datasetOrder())
```

As seen from the signature above, `getAllPlotData` takes in a `Point` to find the `PlotData` closest to that point within the `withinDistance` for all datasets listed in `datasetKeys`.

The calculation is done by looping through each of the `pixelPoint`s in `getAllPlotData` and finding the closest point and reporting the appropriate `selection` / `data` information under the given circumstances.

Note that this is done without regard of the shapes of the selections, so this calculation may be inaccurate if a user were to expect to query a `Plot.Bar` in regards to the rectangle shapes instead of the singular point on the rectangle.  As a first step and as well as because Plottable is not intended to be a graphics calculation library, Plottable will take the simpler approach of comparing simple points to calculate the information.  If users want to achieve a more accurate representation of `getClosestPlotData`, note that `getAllPlotData` has been implemented using only the public API, and that there is flexibility in using the `generateProjectors` API to figure out shape information.

### `onWheel` API on `Dispatcher.Mouse`

When scrolling using the mouse wheel on a document, these would generate a `wheel` event that could be listened to.  Thus, the `onWheel` API has been created on `Dispatcher.Mouse` to expose a callback to call if the `wheel` event has been intercepted.  The signature is

```typescript
public onWheel(key: any, callback: MouseCallback): Dispatcher.Mouse
```

It defaults to broadcasting the event information through the broadcaster as well as the mouse position as with the best of the event API and can be set through the setter API.

## Bugfixes

* `Plot.Line` used to report a line selection per datum, even though the line is represented by the entire dataset.  Now there is only a line selection per dataset.

## API-Breaking Changes

## Other notes

## Upgrade Instructions

## Future Changes

### Release Song