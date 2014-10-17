# 0.33.1
## Bugfixes
Fixed a bug that occasionally caused left-aligned category axes to be shifted too far to the left, resulting in their overlapping other components or falling off the edge of the SVG.
# 0.34.0

## Features
* provide an API endpoint for retrieving original ticks from `D3.scale` - `getDefaultTicks()`
* provide an API endpoint to provide custom tick generator for `Scale.AbstractQuantitative` - `tickGenerator(generator: TickGenerator)` where:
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
