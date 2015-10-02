## Features
### Cropped Rendering on `Plots.Line`
There is now a performance improvement option added on `Plots.Line` to only render lines that are shown on screen.  This option is enabled by default.

Try it out: http://jsfiddle.net/yxpq4uuv/7/

API Additions:
```typescript
/**
 * Gets if croppedRendering is enabled
 *
 * When croppedRendering is enabled, lines that will not be visible in the viewport will not be drawn.
 */
public croppedRenderingEnabled(): boolean;

/**
 * Sets if croppedRendering is enabled
 */
public croppedRenderingEnabled(croppedRendering: boolean): Plots.Line<X>;
```

### Time Axis Localization
A new library has been in order to effectively deal with localization on `Axes.Time` with the utilization of MomentJS.  Check it out at https://github.com/palantir/plottable-moment

When the library loads, it will override the default configuration list of `Axes.Time` in order to account for the current locale.

Try it out: https://jsfiddle.net/zsfkg32b/19/

## Bug Fixes
* Modified the logic in `pointerMove`, `pointerExit`, and `pointerEnter` so that a point under overlay is considered outside of the `Component` [(2416)](https://github.com/palantir/plottable/issues/2416)
* In `Bar.Plot`,`pixelPoint()` returns the correct data point, which is used when finding the correct nearest bar [(2793)](https://github.com/palantir/plottable/issues/2793)
* The end tick marks in `TimeAxis` have the same length when `tierlabelPoistion` is set to "center" [(2800)](https://github.com/palantir/plottable/issues/2800)