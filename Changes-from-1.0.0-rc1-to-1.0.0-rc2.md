# API Changes

## `Core.Colors` 

`Core.Colors` has been deleted.  You can retrieve colors by using 
```javascript
new ColorScale().range()
```
This will be correct even if you make CSS changes, which the old `Color` class would not be.

## `Plots`
* `generateProjectors()` has been removed.



## `Plots.Bar`
The orientation of `Plots.Bar` is now set as follows:
```Typescript
new Plots.Bar(xScale, yScale, Plots.Bar.ORIENTATION_VERTICAL);
new Plots.Bar(xScale, yScale, Plots.Bar.ORIENTATION_HORIZONTAL);
```

## `Plots.StackedPlot`
`StackedPlot` was transformed into a set of static utilities called `Plottable.StackedPlotUtils`. *this will move to `Plots.StackedPlotUtils` in rc3*.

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

Example fiddle: http://jsfiddle.net/temt44gx/7/
