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


## API Breaks

## Upgrade Instructions

## Future Changes
