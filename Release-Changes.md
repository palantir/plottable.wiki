# v0.43.0

## Features
* When allowing bar plots to set the widths of the bars automatically, the edges of the component space is considered during the width calculation to avoid spilling past the edge.

## Bugfixes
* Axis labels are now confined to their BoundingBox within the SVG ([#1501](https://github.com/palantir/plottable/issues/1501))
* End ticks are consistently visible on both ends of a TimeAxis ([#1509](https://github.com/palantir/plottable/issues/1509))
* Tick labels now show up in regular intervals ([#1196](https://github.com/palantir/plottable/issues/1196))
 
## API Breaks

### Typescript API Breaks

## Other notes

## Upgrade Instructions

## Future Changes
* As we have upgraded our library to use Typescript 1.4, we are moving in the near future to actually use some of its features like union typing.  Our library as of the current moment should still be compatible with Typescript 1.3, but we will not be compatible with it in the near future.

### Release Song
