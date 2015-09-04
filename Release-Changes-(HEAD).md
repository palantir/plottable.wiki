This week, Plottable is releasing Axis Annotations, special labels on `Axes` that can call out interesting or important values.  `InterpolatedColorLegend`s can now expand in the 'long' direction to take up as much space as they're given.  There is also a configuration point for removing `<title>` elements from the DOM.

A bug fix on `entityNearest()` for `Plots.Bar` now correctly identifies the nearest entity, even if it is only partially drawn on the SVG.  `Plots.Rectangle` and `Plots.Bar` now render the same color blue as all other Plottable `Plots` by default. 

## Features
### Axis Annotations
Axis annotations are a visualization on top of an axis that places certain tick values into separate containers. This allows for these ticks to present themselves as a bit more special to the user than other ticks.

![screen shot 2015-08-18 at 5 13 37 pm](https://cloud.githubusercontent.com/assets/1448299/9346051/8388ff32-45cc-11e5-840f-e66f1dbead53.png)

The annotations can be styled using CSS using the following selectors:
 - `.plottable .axis .annotation-circle`
 - `.plottable .axis .annotation-line`
 - `.plottable .axis .annotation-rect`

New API points:
```typescript
/**
 * Gets the annotated ticks.
 */
annotatedTicks(): D[];
/**
 * Sets the annotated ticks.
 */
annotatedTicks(annotatedTicks: D[]): Axis<D>;
/**
 * Gets the formatter for the annotations
 */
annotationFormatter(): Formatter;
/**
 * Sets the formatter for the annotations.
 */
annotationFormatter(annotationFormatter: Formatter): Axis<D>;
/**
 * Gets if annotations are enabled
 */
annotationsEnabled(): boolean;
/**
 * Sets if annotations are enabled.
 */
annotationsEnabled(annotationsEnabled: boolean): Axis<D>;
/**
 * Gets the count of annotation tiers to render.
 */
annotationTierCount(): number;
/**
 * Sets the count of annotation tiers to render.
 */
annotationTierCount(annotationTierCount: number): Axis<D>;
```
Try it out: https://jsfiddle.net/bluong63/0y30f2q3/2/

Another example, combining axis annotations with `DragBoxLayer`: https://jsfiddle.net/bluong63/nup2ya6w/1/


### Expanding `InterpolatedColorLegend`
`InterpolatedColorLegend` can now expand to occupy all space in its "long" direction, using `expands(true)`.
![screen shot 2015-09-03 at 4 29 17 pm](https://cloud.githubusercontent.com/assets/1817638/9673431/01b6b51e-5259-11e5-96da-c576ff7b7b6a.png)

New API points:
```typescript
/**
 * Gets whether the InterpolatedColorLegend expands to occupy all offered space in the long direction
 */
public expands(): boolean;
/**
 * Sets whether the InterpolatedColorLegend expands to occupy all offered space in the long direction.
 */
public expands(expands: boolean): InterpolatedColorLegend;
```

Try it out: http://jsfiddle.net/ztsai/wgx8o4ua/


### Configuration option for `<title>` elements
Plottable `Legend`s normally show a tooltip when hovering over the text in an entry. This can be helpful if the text would be cut off:

<img width="298" alt="legend tooltip truncated" src="https://cloud.githubusercontent.com/assets/1440449/9647097/749756cc-518e-11e5-8e1e-609f83b23b44.png">

These titles can be disabled by setting the following configuration option to `false`:
```Typescript
module Plottable {
  export module Configs {
    /**
     * Specifies if Plottable should add <title> elements to text.
     */
     var ADD_TITLE_ELEMENTS: boolean;
  }
}
```
**NOTE**: The option has to be set before the `Legend` is rendered.


## Bug Fixes
* Previously, `Plots.Bar` entities lying below the baseline and partially out of the SVG were not considered by `entityNearest()`. This has been fixed. [#2670](https://github.com/palantir/plottable/issues/2670)
* `Plots.Rectangle` and `Plots.Wheel` used to render black if the fill wasn't explicitly set. Now Both plots render the same default color as all other `Plots`. [#2720](https://github.com/palantir/plottable/pull/2720)