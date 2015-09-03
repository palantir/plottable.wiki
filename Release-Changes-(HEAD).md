## Features
### Axis Annotations
Axis annotations are a visualization on top of an axis that places certain tick values into separate containers. This allows for these ticks to present themselves as a bit more special to the user than other ticks.

![screen shot 2015-08-18 at 5 13 37 pm](https://cloud.githubusercontent.com/assets/1448299/9346051/8388ff32-45cc-11e5-840f-e66f1dbead53.png)

The annotations can be styled through css.  To style the annotation circles, you can use the selector `.plottable .axis .annotation-circle`.  To style the annotation lines, you can use the selector `.plottable .axis .annotation-line`.  To style the annotation rectangles, you can use the selector `.plottable .axis .annotation-rect`.

Try it out: https://jsfiddle.net/86trca4u/29/

Note that due to the visual nature of annotations, they can be used to back visualizations with DragBoxes.

Here is an example: https://jsfiddle.net/pmzwesvc/1/

API Additions:
```typescript
/**
 * The css class applied to each annotation line, which extends from the axis to the rect.
 */
static ANNOTATION_LINE_CLASS: string;
/**
 * The css class applied to each annotation rect, which surrounds the annotation label.
 */
static ANNOTATION_RECT_CLASS: string;
/**
 * The css class applied to each annotation circle, which denotes which tick is being annotated.
 */
static ANNOTATION_CIRCLE_CLASS: string;
/**
 * The css class applied to each annotation label, which shows the formatted annotation text.
 */
static ANNOTATION_LABEL_CLASS: string;
/**
 * Gets the annotated ticks
 */
annotatedTicks(): D[];
/**
 * Sets the annotated ticks
 *
 * @returns {Axis} The calling Axis.
 */
annotatedTicks(annotatedTicks: D[]): Axis<D>;
/**
 * Gets the formatter for the annotations
 */
annotationFormatter(): Formatter;
/**
 * Sets the formatter for the annotations
 *
 * @returns {Axis} The calling Axis.
 */
annotationFormatter(annotationFormatter: Formatter): Axis<D>;
/**
 * Gets if annotations are enabled
 */
annotationsEnabled(): boolean;
/**
 * Sets if annotations are enabled
 *
 * @returns {Axis} The calling Axis.
 */
annotationsEnabled(annotationsEnabled: boolean): Axis<D>;
/**
 * Gets the count of annotation tiers to render.
 */
annotationTierCount(): number;
/**
 * Sets the count of annotation tiers to render.
 *
 * @returns {Axis} The calling Axis.
 */
annotationTierCount(annotationTierCount: number): Axis<D>;
```

### Enable `InterpolatedColorLegend` to span the entire space in its long direction
```typescript
/**
 * Gets whether the InterpolatedColorLegend expands to occupy all offered space in the long direction
 */
public expands(): boolean;
/**
 * Sets whether the InterpolatedColorLegend expands to occupy all offered space in the long direction
 *
 * @param {expands} boolean
 * @returns {InterpolatedColorLegend} The calling InterpolatedColorLegend.
 */
public expands(expands: boolean): InterpolatedColorLegend;
```

![screen shot 2015-09-03 at 4 29 26 pm](https://cloud.githubusercontent.com/assets/1817638/9673425/fffbe424-5258-11e5-9f1e-6b7c5fa07c0e.png) v.s.
![screen shot 2015-09-03 at 4 29 17 pm](https://cloud.githubusercontent.com/assets/1817638/9673431/01b6b51e-5259-11e5-96da-c576ff7b7b6a.png)

try it here: http://jsfiddle.net/ztsai/wgx8o4ua/

## Bug Fixes
* Previously, `Plots.Bar` entities lying below the baseline and partially out of the SVG were not considered by `entityNearest()`. This has been fixed. [#2670](https://github.com/palantir/plottable/issues/2670)