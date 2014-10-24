# 0.34.0

## Features
* Add in `Interaction.Hover`, which works with `Plot.Scatter`, `Plot.ClusteredBar`, `Plot.VerticalBar`, and `Plot.`(`Vertical`/`Horizontal`)`Bar`. `Interaction.Hover` takes two callbacks:
 - `onHoverOver((hoverData: HoverData) => any)`: Called when the user mouses over new elements; is passed the `HoverData` associated with elements the user *has just hovered over*.
 - `onHoverOut(callback: (hoverData: HoverData) => any)`: Called when the user mouses out of elements; is passed the `HoverData` associated with elements the user *is no longer hovering over*.

`HoverData` is an object containing the data and D3 Selection associated with items that were hovered over or out:
```Typescript
  export interface HoverData {
    data: any[];
    selection: D3.Selection;
  }
```

You can call `hoverInteraction.getCurrentHoverData()` to retrieve the `HoverData` associated with all elements the user is hovering over.

* Provide an API endpoint for retrieving original ticks from `D3.scale` - `getDefaultTicks()`
* Provide an API endpoint to provide custom tick generator for `Scale.AbstractQuantitative` - `tickGenerator(generator: TickGenerator)` where:
```
interface TickGenerator<D> {
  (scale: Plottable.Scale.AbstractQuantitative<D>): D[]
}
```
## Bugfixes
* On StackedPlots, one can expect the stacking to happen if project was called after addDataset.
* On StackedAreaPlots, the y-accessor is now not ignored when plotting.
* On StackedPlots, any string data is coerced to numbers when plotting and stacking.
* On StackedPlots, stacking a 0-length dataset (from adding and then removing all datasets) no longer causes an error.

## API Breaks
We removed some unused interfaces here (https://github.com/palantir/plottable/pull/1211). In the unlikely case that you were referencing an obscure, unused interface within Plottable, this may constitute a minor API break. Just remove references to the outdated interface to fix. 

## Upgrade Instructions

## Future Changes
