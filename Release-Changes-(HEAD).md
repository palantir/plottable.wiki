## Features
### `entitiesAt()` on `Plots.Scatter`
* Users can now query for `Entities` that contain a given point on `Plots.Scatter` with `.entitiesAt()`

### Labels on `Plots.Rectangle`
* `Plots.Rectangle` now supports labels:

    ```Rectangle.label(label?: Accessor<string>)```: gets/sets label accessor

    ```Rectangle.labelsEnabled(enabled?: boolean)```: gets/sets label enabled status

### Autorange Smooth
When panning and zooming on a plot that is having an autorangeMode set to either "x" or "y" the entire User Experience is smoother. This affects Line Plot, Area Plot and Stacked Area Plot (and all future descendants of Line Plot)

* Without feature enabled: http://jsfiddle.net/2cghgtfk/3/
* With feature enabled: http://jsfiddle.net/2cghgtfk/4/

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

## Bugfixes
* `Axes.Time` now properly includes uses its `margin()` ([#2042](https://github.com/palantir/plottable/issues/2042)).
* Visual improvement to `Plots.Pie` sector stroke ([#2492](https://github.com/palantir/plottable/issues/2492)).
* Negative values no longer rendered on `Plots.Pie` ([#2611](https://github.com/palantir/plottable/issues/24611)).