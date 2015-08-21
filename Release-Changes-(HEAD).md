Plottable users can now place labels on `Plots.Rectangle`. We've added an `autorangeSmooth()` option for `Plots.Line` and `Plots.Area`. Plots with `autorangeMode()` turned on have been very jerky during panning, but using `autorangeSmooth()` makes the movement smoother. Plottable has also built `entitiesAt()` for `Plots.Scatter`, allowing the user to identify symbols containing a given point.

Bug fixes include cleaner strokes on `Plots.Pie` sectors. Also, `Plots.Pie` has stopped accepting negative values, eliminating several bugs. `Axis.Time` will now use `margin()` correctly; previously the call had no effect.

## Features
### `entitiesAt()` on `Plots.Scatter`
Users can now query for `Entities` that contain a given point on `Plots.Scatter` with `.entitiesAt()`

![entitiesat](https://cloud.githubusercontent.com/assets/7527733/9417383/a8827b0c-4800-11e5-9bf1-f98e5abe9db4.png)

```typescript
/**
 * Gets the Entities at a particular Point.
 *
 * @param {Point} p
 * @returns {PlotEntity[]}
 */
entitiesAt(p: Point)
```

Try it out: http://jsfiddle.net/ztsai/ufv4kea3/

### Labels on `Plots.Rectangle`
<img width="412" alt="screen shot 2015-08-21 at 12 06 10 pm" src="https://cloud.githubusercontent.com/assets/1440449/9416885/139c7f22-47fd-11e5-980a-9c96dfa23370.png">

`Plots.Rectangle` now supports data-backed labels. Labels [will not appear](http://jsfiddle.net/hhdqno45/11/) if they are partially covered by another rectangle.

* Use `labelsEnabled()` to enable/disable labels:
```typescript
/**
 * Gets whether labels are enabled.
 *
 * @returns {boolean}
 */
labelsEnabled(): boolean;
/**
 * Sets whether labels are enabled.
 * Labels too big to be contained in the rectangle, cut off by edges, or blocked by other rectangles will not be shown.
 *
 * @param {boolean} labelsEnabled
 * @returns {Rectangle} The calling Rectangle Plot.
 */
labelsEnabled(enabled: boolean): Plots.Rectangle<X, Y>;
```

* Use `label()` to set the text of labels:
```typescript
/**
 * Gets the accessor for labels.
 *
 * @returns {Accessor<string>}
 */
label(): Accessor<string>;
/**
 * Sets the text of labels to the result of an Accessor.
 *
 * @param {Accessor<string>} label
 * @returns {Plots.Rectangle} The calling Rectangle Plot.
 */
label(label: Accessor<string>): Plots.Rectangle<X, Y>;
```

Try it out: http://jsfiddle.net/ztsai/85ndejru/


### Autorange Smooth
When panning and zooming on a plot with `autorangeMode()` set, the interaction has historically been very jerky. The movement can be made smoother by enabling `autorangeSmooth()`. This affects `Plots.Line`, `Plots.Area` and `Plots.StackedArea`.

Inital values chosen for domains may be messy. `SnappingDomainEnabled(true)` will choose cleaner values for `Plots.Scales` domains.

* Without `autorangeSmooth()` enabled: http://jsfiddle.net/vxa04vek/
* With `autorangeSmooth()` enabled: http://jsfiddle.net/vxa04vek/1/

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

Adding datasets in batches using `Plots.datasets()` is now faster. 

150 Datasets - Speedup `90x`
* Before: http://jsfiddle.net/6jd666s4/ - `3300 ms`
* After: http://jsfiddle.net/6jd666s4/1/ - `36 ms`

Note that this does not affect the `Plot.addDataset()` or `Plot.removeDataset` endpoints. We now recommend using `Plots.Datasets()` to add multiple datasets.

## Bugfixes
* `Axes.Time` now properly includes uses its `margin()`. Previously arguments given to `margin()` were not taken into consideration. ([#2042](https://github.com/palantir/plottable/issues/2042)).
* `Plots.Pie` sector stroke has had visual improvements ([#2492](https://github.com/palantir/plottable/issues/2492)).
* Negative values no longer render on `Plots.Pie`, eliminating bugs related to visual misrepresentation of data and the `Plots.entities()` endpoint. ([#2611](https://github.com/palantir/plottable/issues/24611)).