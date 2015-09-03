## Features
### Axis Annotations
Axis annotations are a visualization on top of an axis that places certain tick values into separate containers. This allows for these ticks to present themselves as a bit more special to the user than other ticks.

Below is a simple example:

![screen shot 2015-08-18 at 5 13 37 pm](https://cloud.githubusercontent.com/assets/1448299/9346051/8388ff32-45cc-11e5-840f-e66f1dbead53.png)

Note that the annotations will reside in its own annotation area of the axis taking up as much space as the set number of annotation tiers.  Under the situation where annotations were to collide if they are to be put in the same tier, they would be placed in the next tier.  If the annotation were to render outside the annotation area, the annotation is hidden.

Note that the annotations are placed below the axis area in the above example with a "bottom" orientation axis.  They will be placed above the axis area with a "top" orientation axis, right of the axis area with a "right" orientation axis , and left of the axis area with a "left" orientation axis.

To best calculate collisions, "left" and "right" orientation axes have the annotation labels rotated by 90 degrees.

This feature should work with all types of Axes.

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