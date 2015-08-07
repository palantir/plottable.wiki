## Features
### Short Scale Formatter
Added `Formatters.shortScale()`, which formats large values using [short scale](https://en.wikipedia.org/wiki/Long_and_short_scales) suffixes. For example, `1 200 000` will be shortened to `1.2M`.

The available suffixes are
- K - thousands - 10 ^ 3
- M - millions - 10 ^ 6
- B - billions - 10 ^ 9
- T - trillions - 10 ^ 12
- Q - quadrillions - 10 ^ 15

Values larger than 10 ^ 18 will be displayed in scientific notation.

### API for Key Release Event Handler
`Interaction.Key` can now listen for key release events:

* `onKeyRelease(keyCode, callback)` registers `callback` to be called when the key associated with `keyCode` is released.
* `offKeyRelease(keyCode, callback)` removes the registered `callback`.

The callbacks will only be called if the key was pressed with the cursor inside the `Component` that the `Interaction.Key` is attached to.

Try it out: http://jsfiddle.net/ztsai/5c6djgco/4/

### Setting symbol opacity on Legends
Users can now set the opacity of the symbols on a Legend to be either a constant value or to be a function.

API Additions:
```typescript
/**
 * Gets the opacity of the symbols of the Legend.
 *
 * @returns {(datum: any, index: number) => number}
 */
symbolOpacity(): (datum: any, index: number) => number;

/**
 * Sets the opacity of the symbols of the Legend.
 *
 * @param {number | ((datum: any, index: number) => number)} symbolOpacity
 * @returns {Legend} The calling Legend
 */
symbolOpacity(symbolOpacity: number | ((datum: any, index: number) => number)): Legend;
```

Thanks to **[@yqlu](https://github.com/yqlu)** for this feature!

Try it out: http://plnkr.co/edit/nyEuE8L7rekfoftjeOSt?p=preview

### `entitiesIn()` on `Plots.Scatter`
Users can now query for entities within a certain range or bounds on `Plots.Scatter` using an API mirroring `Plots.Bar`

API Additions:
```typescript
/**
 * Gets the Entities that intersect the Bounds.
 *
 * @param {Bounds} bounds
 * @returns {PlotEntity[]}
 */
entitiesIn(bounds: Bounds): PlotEntity[];
/**
 * Gets the Entities that intersect the area defined by the ranges.
 *
 * @param {Range} xRange
 * @param {Range} yRange
 * @returns {PlotEntity[]}
 */
entitiesIn(xRange: Range, yRange: Range): PlotEntity[];
```

Try it out: http://jsfiddle.net/bluong63/o3s4wst5/

### Line interpolation
Smooth point interpolation can be achieved via the `interpolator()` endpoint. This is only available for `Plots.Line` and `Plots.Area`

New API points
```typescript
/**
 * Gets the interpolation function associated with the plot.
 *
 * @return {string | (points: Array<[number, number]>) => string)}
 */
interpolator(): string | ((points: Array<[number, number]>) => string);
/**
 * Sets the interpolation function associated with the plot.
 *
 * @param {string | points: Array<[number, number]>) => string} interpolator Interpolation function
 * @return Plots.Line
 */
interpolator(interpolator: string | ((points: Array<[number, number]>) => string)): Plots.Line<X>;
interpolator(interpolator: "linear"): Line<X>;
interpolator(interpolator: "linear-closed"): Line<X>;
interpolator(interpolator: "step"): Line<X>;
interpolator(interpolator: "step-before"): Line<X>;
interpolator(interpolator: "step-after"): Line<X>;
interpolator(interpolator: "basis"): Line<X>;
interpolator(interpolator: "basis-open"): Line<X>;
interpolator(interpolator: "basis-closed"): Line<X>;
interpolator(interpolator: "bundle"): Line<X>;
interpolator(interpolator: "cardinal"): Line<X>;
interpolator(interpolator: "cardinal-open"): Line<X>;
interpolator(interpolator: "cardinal-closed"): Line<X>;
interpolator(interpolator: "monotone"): Line<X>;
```

## Bugfixes
* `deferredRendering()` now works correctly when `autorangeMode()` is set ([#2538](https://github.com/palantir/plottable/issues/2538)).
* `Interactions.PanZoom` no longer affects multiple `Component`s on iPad ([#2510](https://github.com/palantir/plottable/issues/2510)).
* Labels are no longer drawn for invalid slice values on `Plots.Pie` ([#2556](https://github.com/palantir/plottable/issues/2556)).
* Clicks/drags now register correctly on desktop Safari ([#2454](https://github.com/palantir/plottable/issues/2454)).
* `Label` now throws an error if passed a non-`string` value for the text ([#2574](https://github.com/palantir/plottable/pull/2574)).
* `Gridlines` now render correctly if drawn on their own ([#2532](https://github.com/palantir/plottable/issues/2532)).

## Deprecations

## New API points