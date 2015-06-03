# API Changes

## `Axis.Category`
* Constructor no longer defaults to "bottom" for the orientation

## `Drawer`
* `Plottable.Drawers.AbstractDrawer` has been moved/renamed to `Plottable.Drawer`
* The `setClass()` endpoint has been removed.

## `Drawers.Element`
* The `svgElement()` endpoint has been removed.

## `Plots.Bar`
* There exists a new API endpoint `orientation()` which returns `"vertical"` or `"horizontal"` as expected