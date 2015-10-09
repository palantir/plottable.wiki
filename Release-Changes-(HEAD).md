

## Features
### Down Sampling on `Plots.Line`
Downsampling will merge two consecutive lines that have the same slope. It decreases the number of lines rendered in the plot. This feature is helpful when a large number of lines are drawn in time series Line Plot or Area Plot. Stacked Area Plot does not support down sampling.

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
* Extents are recomputed for Scales attached to `Plots.Bar` when the default bar width changes ([#2857](https://github.com/palantir/plottable/pull/2857#event-430639217)).
* In`top` orientation TimeAxis, TickLabels are now visible when `tickLabelPosition` is set to `center` ([#2831](https://github.com/palantir/plottable/pull/2831))
* Previously, the default `comparator` of Legend does not sort the entries correctly when customized `formatter` is used. Now by default, Legend entries are sorted according to the domain values of the Legend's Scales.Color.([#2843](https://github.com/palantir/plottable/pull/2843))
* Deprecated `_computedWidth` and `_computedHeight` on `Axes` due to premature optimization ([#2852](https://github.com/palantir/plottable/pull/2852))