Plottable has released another type of performance improvement for Plots.Line and Plots.Area. Downsampling will result in a faster rendering time initially, and during `Interactions.PanZoom`.

Issues with rendering a single bar on `Plots.Bar` have been fixed.  A `top` oriented `Axes.Time` will now show labels in the 'center' position. `Legend`s default comparator sorts formatted entries correctly. `_computedWidth` and `_computedHeight` have been deprecated on `Axes` because ...

## Features
### Downsampling on `Plots.Line`
Downsampling decreases the number of lines rendered by `Plots`, without removing interesting data points. This feature is helpful when a large number of lines are drawn on `Plots.Line` or `Plots.Area`. `Plots.StackedArea` does not support downsampling.

Try it out: http://jsfiddle.net/yxpq4uuv/42/

```typescript
/**
  * Gets if downsampling is enabled
  * 
  * When downsampling is enabled, two consecutive lines with the same slope will be merged to one line.
  */
public downsamplingEnabled(): boolean;
/**
  * Sets if downsampling is enabled
  * 
  * @returns {Plots.Line} The calling Plots.Line
  */
public downsamplingEnabled(downsampling: boolean): Plots.Line<X>;
```

## Bug Fixes
* Since 1.7.0, `Plots.Bar` would not choose good default domains when only one bar was rendered. Now, Extents are recomputed for Scales attached to `Plots.Bar` when the default bar width changes, and `Plots` with one bar will render correctly. ([#2857](https://github.com/palantir/plottable/pull/2857#event-430639217)).
* `Axes.Time` did not support 'center' 'tickLabelPosition' while the axis was `top` oriented until now ([#2831](https://github.com/palantir/plottable/pull/2831))
* Previously, the default 'Legend` `comparator`  did not sort entries correctly when a custom formatter was used. Now by default, entries are sorted to match the order of the domain values of the `Legend`'s `Scales.Color`.([#2843](https://github.com/palantir/plottable/pull/2843))
* `Plottable` was doing unnecessary caching. We have deprecated `_computedWidth` and `_computedHeight` on `Axes` due to premature optimization. There should be no behavior changes. ([#2852](https://github.com/palantir/plottable/pull/2852))