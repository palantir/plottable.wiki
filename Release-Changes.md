# v0.43.0

## Features
* When allowing bar plots to set the widths of the bars automatically, the edges of the component space is considered during the width calculation to avoid spilling past the edge.
* Ordinal Scales have been vastly revamped.  Each of the changes are outlined below.
  * Ordinal Scales used to have two modes for how they map their domain onto the range: "points" and "bands".  "Points" mode interprets each item in the domain as a point to place onto the scale, whereas "bands" mode interprets each item to take up a band (an alloted area) on the scale.  "Points" mode has been removed, since we found some features of the "bands" mode to be more useful, and maintaining two modes for the scale has led to architectural annoyances.  As a result, the rangeType API has been removed.
  * The scale function in Ordinal Scales used to scale to the beginning of the band, but now it scales to the center.  This is so aspects like merging a line plot on a bar plot would not have the line plot points to the left corner of the bar.
  * innerPadding and outerPadding API have been revamped and implemented to be a proportion of the band width.
    * innerPadding is defined as the padding in between bands.
    * outerPadding is defined as the padding between the outer bands and the edge of the scale.
  * fullBandStartAndWidth has been renamed and reimplemented as stepWidth, which is defined as the space a step takes up.

### `Component` Origin Methods
Two methods have been added to `Component`s:
 * `origin()` gets the location of the Component's upper-left-corner relative to its parent.
 * `originToSVG()` gets the location of the Component's upper-left corner relative to the root `<svg>` node.

## Bugfixes
* Axis labels are now confined to their BoundingBox within the SVG ([#1501](https://github.com/palantir/plottable/issues/1501))
* End ticks are consistently visible on both ends of a TimeAxis ([#1509](https://github.com/palantir/plottable/issues/1509))
* Tick labels now show up in regular intervals ([#1196](https://github.com/palantir/plottable/issues/1196))
 
## API Breaks
* innerPadding and scale functions on OrdinalScales now behave very differently.
* fullBandStartAndWidth has been renamed and revamped into stepWidth.  It no longer takes an argument and only returns the width portion.

### Typescript API Breaks

## Other notes

## Upgrade Instructions
* The innerPadding() API used to return the padding in a pixel amount, but now it is returned as a proportion.  If you still want the padding amount in pixels, you can do the calculation ordinalScale.fullBandWidth() - ordinalScale.rangeBand() to achieve this value.
* Since scale() now returns the middle of the band, this should help in interacting with merging bar plots and line plots and the like.  However if you still desire the start of the band, then subtracting ordinalScale.rangeBand() / 2 from the scaled value should achieve this.
* If you were using the second return argument of fullBandStartAndWidth, then you should replace all occurrences with fullBandWidth

## Future Changes
* As we have upgraded our library to use Typescript 1.4, we are moving in the near future to actually use some of its features like union typing.  Our library as of the current moment should still be compatible with Typescript 1.3, but we will not be compatible with it in the near future.

### Release Song
