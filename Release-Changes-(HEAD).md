# v1.2.0
## Features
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


## Performance Improvements
### Plot Pan Zoom
Testing for 8000 points on a scatter plot
- Before: http://jsfiddle.net/rk0sx69o/8/ `175 ms`
- After: http://jsfiddle.net/rk0sx69o/7/ `3 ms`

## Bugfixes
* `Plot.StackedBar` now displays correctly when using `Scales.ModifiedLog` in the direction of stacking ([#2304](https://github.com/palantir/plottable/issues/2304)).