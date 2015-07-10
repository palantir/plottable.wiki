
## Renames
* `tickLength()` -> `innerTickLength()`. The former method still exists, but has been marked as deprecated

## Features

* `DragBoxLayer` now has an `enabled()` method that lets you easily turn the interaction on and off.  Disabling will not hide the drag box, but will prevent user input from changing it until it is again enabled. Check it out: http://jsfiddle.net/jksm96wh/

## Deprecations
All deprecated fields and methods are eligible for deletion in 2.0.

* `MILLISECONDS_IN_ONE_DAY` is deprecated.  Because of time zones, it is not a fixed quantity.
* `Formatters.relativeDate()` is deprecated as it is impossible to compute correctly without timezone data.
* `Axis.tickLength()` is deprecated as it was replaced by `Axis.innerTickLength()`

## Performance improvements
* Where there are many plots on the same page, performance has been improved by cacheing CSS colors and cleaning up code.

## New API points
- `Plottable.Scales.Color.invalidateColorCache()`. Should be used if the user decides to dynamically adjust the CSS stylesheets before creating a new color scale
- `DragBoxLayer.enabled()`. Should be used to enable / disable / freeze the dragboxlayer without removing it from the page.

## Thank you

  * Thanks to **[@estas](https://github.com/estas)** for the PR!