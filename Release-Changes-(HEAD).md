## Features
### `entitiesAt()` on `Plots.Scatter`
* Users can now query for `Entities` that contain a given point on `Plots.Scatter` with `.entitiesAt()`

### Labels on `Plots.Rectangle`
* `Plots.Rectangle` now supports labels:

    ```Rectangle.label(label?: Accessor<string>)```: gets/sets label accessor

    ```Rectangle.labelsEnabled(enabled?: boolean)```: gets/sets label enabled status

### Autorange Smooth
When panning and zooming on a plot that is having an autorangeMode set to either "x" or "y" the entire User Experience is smoother. This affects Line Plot, Area Plot and Stacked Area Plot (and all future descendants of Line Plot)

* Without feature enabled: http://jsfiddle.net/vxa04vek/
* With feature enabled: http://jsfiddle.net/vxa04vek/1/

New API points

`QuantitativeScale`
```typescript
/**
 * Gets whether or not the scale snaps its domain to nice values.
 */
snappingDomainEnabled(): boolean;
/**
 * Sets whether or not the scale snaps its domain to nice values.
 */
snappingDomainEnabled(snappingDomainEnabled: boolean): QuantitativeScale<D>;
```

`Plots.Line`
```typescript
/**
 * Gets whether or not the autoranging is done smoothly.
 */
autorangeSmooth(): boolean;
/**
 * Sets whether or not the autorange is done smoothly.
 *
 * Smooth autoranging is done by making sure lines always exit on the left / right side of the plot
 * and deactivating the nice domain feature on the scales
 */
autorangeSmooth(autorangeSmooth: boolean): Plots.Line<X>;
```

## Performance improvements

### Adding datasets in batches 90x perf improvement
Adding datasets in batches by using `Plot.datasets()` is now faster. 

150 Datasets (as requested) - Speedup `90x`
* Before: http://jsfiddle.net/cn9x2p5j/2/ - `3300 ms`
* After: http://jsfiddle.net/cn9x2p5j/3/ - `36 ms`

Note that this does not affect the `Plot.addDataset()` or `Plot.removeDataset` on their own.

## Bugfixes
* `Axes.Time` now properly includes uses its `margin()` ([#2042](https://github.com/palantir/plottable/issues/2042)).
* Visual improvement to `Plots.Pie` sector stroke ([#2492](https://github.com/palantir/plottable/issues/2492)).
* Negative values no longer rendered on `Plots.Pie` ([#2611](https://github.com/palantir/plottable/issues/24611)).