# API Changes

## `Core.Colors` 

`Core.Colors` has been deleted.  Since the default Plottable colors are now driven by CSS, you can retrieve the colors using:
```javascript
var colors = new ColorScale().range();
```

## `Plots`
* `generateProjectors()` has been removed.

## `Plots.Bar`
The orientation of `Plots.Bar` is now set as follows:
```Typescript
new Plots.Bar(xScale, yScale, Plots.Bar.ORIENTATION_VERTICAL);
new Plots.Bar(xScale, yScale, Plots.Bar.ORIENTATION_HORIZONTAL);
```

## `Plots.StackedPlot`
`StackedPlot` was transformed into a set of `static` utilities called `Plottable.StackedPlotUtils`. *This will move to `Plots.StackedPlotUtils` in rc3*.

## `Plots.XYPlot`
The methods `automaticallyAdjustXScaleOverVisiblePoints()` and `automaticallyAdjustYScaleOverVisiblePoints()` have been combined into a single method, `autorange()`.  The qutorange functionality is now set as follows:
```Typescript
xyPlot.autorange("x"); // to adjust the x scale based on the y domain
xyPlot.autorange("y"); // to adjust the y scale based on the x domain
xyPlot.autorange("none"); // to disable this functionality completely.
```

## `Legend`
* `.sortFunction()` -> `.comparator()`

## `Accessor`
* The signature for an `Accessor` has been changed to not include the `PlotMetadata` as an argument:
```Typescript
export interface Accessor<T> {
  (datum: any, index: number, dataset: Dataset): T;
}
```

## `Label`
* `orientation(orientation: string)` is now `angle(angle: number)`
* Angle can be set in the constructor:
```typescript
Plottable.Label(displayText = "", angle = 0)
```
## `Domainer` functionality moved to `QuantitativeScale`
`Domainer`s have been removed. `Domainer`s were previously used when `autoDomain()`-ing a `QuantitativeScale`; their functionality has been moved to the `QuantitativeScale` itself:
```Typescript
padProportion(): number;
padProportion(padProportion: number): QuantitativeScale<D>;
addPaddingException(key: any, exception: D): QuantitativeScale<D>;
removePaddingException(key: any): QuantitativeScale<D>;
addIncludedValue(key: any, value: D): QuantitativeScale<D>;
removeIncludedValue(key: any): QuantitativeScale<D>;
```

## `domainMin()` and `domainMax()`
Two methods have been added for setting only one end of the domain on `QuantitativeScale`:

* `domainMin()` sets the lower end of the domain.
* `domainMax()` sets the upper end of the domain.

If only one is set, the other end of the scale will behave as though it was `autoDomain()`-ed.

Calling both `domainMin(min)` and `domainMax(max) is equivalent to calling `domain([min, max])`. Setting both can reverse the domain on `QuantitativeScale`s that support reversal.

Calling `autoDomain()` will clear both set values, the same way calling `autoDomain()` overrides `domain()`.

Example fiddle: http://jsfiddle.net/fv2a2jej/

## `Scale`s
* The constructors to Plottable's `Scale`s no longer can take in an appropriate D3 Scale as a constructor argument.  Similarly, the `_d3Scale` instance variable has been removed from the parent `Scale` class, removing the need to have a D3 Scale for users extending the `Scale` portion of the library.
