

## Features
### `GuideLineLayer`
<img width="647" alt="screen shot 2015-08-10 at 2 58 24 pm" src="https://cloud.githubusercontent.com/assets/1440449/9185387/5084b7be-3f70-11e5-94d9-0cfdddafe5bb.png">

A `GuideLineLayer` draws a vertical or horizontal line at a specified value or pixel position. The `GuideLineLayer` fully occupies the `Table` cell it is placed in, much like `SelectionBoxLayer`. It has the following API points:
```Typescript
class GuideLineLayer<D> extends Component {

  constructor(orientation: string);

  scale(): QuantitativeScale<D>;
  scale(scale: QuantitativeScale<D>): GuideLineLayer<D>;

  value(): D;
  value(value: D): GuideLineLayer<D>;

  pixelPosition(): number;
  pixelPosition(pixelPosition: number): GuideLineLayer<D>;
}
```

Try it out: http://jsfiddle.net/y8s1yaza/


### `entitiesIn()` on `Plots.Segment` and `Plots.Rectangle`
Users can now query for `Entities` within a certain range or bounds on `Plots.Scatter` and `Plots.Rectangle`:
```
/**
    * Gets the Entities that intersect the Bounds.
    */
entitiesIn(bounds: Bounds): PlotEntity[];
/**
    * Gets the Entities that intersect the area defined by the ranges.
    */
entitiesIn(xRange: Range, yRange: Range): PlotEntity[];
```

### Miscellaneous 
* AutoDomain-ing on a bar plot with wide bars now extends the domain to account for the width of the bar, instead of shrinking the bar

## Bugfixes
* Formatters given a non-integer precision now throw an error instead of having weird silent behavior ([#2527](https://github.com/palantir/plottable/issues/2527)).
* When PanZooming a bar plot, the bars no longer shrink / flicker when the first and last bar cross the edges ([#2545](https://github.com/palantir/plottable/issues/2545)).
* `DragBoxLayer` will no longer show move/resize cursors if it is not `enabled()` ([#2542](https://github.com/palantir/plottable/issues/2542)).
* `Interactions.key.onKeyPress()` only fires once when the key was first pressed ([#2499] (https://github.com/palantir/plottable/issues/2499))