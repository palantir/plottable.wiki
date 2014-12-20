# v0.40.0

## Features
* `Plot.HorizontalBar` and `Plot.VerticalBar` have been merged into a single class `Plot.Bar`.  In order to choose between the two, an additional parameter has been added to the `Plot.Bar` constructor specifying if the `Plot.Bar` should be vertical (default true):
```Typescript
/**
 * Constructs a Bar plot.
 *
 * @constructor
 * @param {Scale} xScale The x scale to use.
 * @param {Scale} yScale The y scale to use.
 * @param {boolean} isVertical if the plot if vertical.
 */
constructor(xScale: Scale.AbstractScale<X, number>,
            yScale: Scale.AbstractScale<Y, number>,
            isVertical = true) {
```
The classes `Plot.Horizontal` and `Plot.Vertical` have been deprecated.

## Bugfixes

## API Breaks

### Typescript API Breaks
`Plot.AbstractBar` has been renamed to `Plot.Bar`.

## Other notes
Aside from the now-deprecated `Plot.HorizontalBar`, the `barAlignment()` method on Bar Plots now only accepts `"left"`, `"center"`, and `"right"` as alignment choices, regardless of if the `Plot` is vertical or horizontal.

## Upgrade Instructions

## Future Changes

### Release Song
