# v0.40.0

## Features
### Unified `Plot.Bar`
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
### Improved Layout Engine
[**@endrjuskr**](https://github.com/endrjuskr) has updated our layout engine

### **svg-typewriter**
Writing text in SVG has always been tricky. The [svg text spec](http://www.w3.org/TR/SVG/text.html#Introduction) indicates that "SVG performs no automatic line breaking or word wrapping", meaning that developers have to implement this functionality themselves; In addition, it is difficult to accurately measure the size of text without writing it.

We have switched to using [**svg-typewriter**](https://github.com/palantir/svg-typewriter) to resolve these problems. Consequently, a number of issues related to [text](https://github.com/palantir/plottable/issues?q=label%3AText+is%3Aissue+is%3Aclosed+) have been fixed.

SVG Typewriter was developed by [**@endrjuskr**](https://github.com/endrjuskr). The library is inlined within Plottable as part of our build process, so there are no changes required to develop using Plottable.

## API Breaks
Aside from the now-deprecated `Plot.HorizontalBar`, the `barAlignment()` method on Bar Plots now only accepts `"left"`, `"center"`, and `"right"` as alignment choices, regardless of if the `Plot` is vertical or horizontal.

### Typescript API Breaks
`Plot.AbstractBar` has been renamed to `Plot.Bar`.

## Other notes

## Upgrade Instructions
You will need to change references to `Plot.VerticalBar` and `Plot.HorizontalBar` as follows:
```Javascript
new Plot.VerticalBar(xScale, yScale) → new Plot.Bar(xScale, yScale, true)
new Plot.HorizontalBar(xScale, yScale) → new Plot.Bar(xScale, yScale, false)
```

## Future Changes

### Release Song
