# v1.2.0
## Features
### Performance Improvement: Deferred Rendering on `XYPlot`s
A deferred rendering option has been added to all `Plot`s except `Plots.Pie`. When enabled with `plot.deferredRendering(true)`, the `Plot` will respond to X and Y `Scale` updates more quickly, improving the performance of `Interactions.PanZoom`, particularly at larger data scales. Because the speedup is accomplished by applying an SVG transformation rather than carrying out a full re-`render()`, parts of the `Plot` may appear distorted when zooming until the `Plot` re-renders a short time later.

`deferredRendering()` defaults to **`false`**.

Try it out: http://jsfiddle.net/e4wg58ec/


### Zoom Limits on `Interactions.PanZoom`
It is now possible to set minimum and maximum limits on zooming on `Interactions.PanZoom`.

**IMPORTANT: this feature only works with `Scales.Linear` and `Scales.Time`**.

This feature works by setting minimum and maximum "extent" (the total size of the domain) for a given `QuantitativeScale` attached to the `Interactions.PanZoom`. When a minimum (or maximum) limit is reached on any `Scale` attached to the `Interaction`, the user will not be able to zoom in (or out) any further.

To get/set a minimum extent:
```Typescript
minDomainExtent<D>(qScale: QuantitativeScale): D;
minDomainExtent<D>(qScale: QuantitativeScale, minDomainExtent: D): Interactions.PanZoom;
```

To get/set a maximum extent:
```Typescript
maxDomainExtent<D>(qScale: QuantitativeScale): D;
maxDomainExtent<D>(qScale: QuantitativeScale, minDomainExtent: D): Interactions.PanZoom;
```
Try it out: http://jsfiddle.net/yu4aw4pe/


## Bugfixes
* `Plot.StackedBar` now displays correctly when using `Scales.ModifiedLog` in the direction of stacking ([#2304](https://github.com/palantir/plottable/issues/2304)).