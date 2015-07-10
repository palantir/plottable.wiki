In this release, we've made further performance improvements, and have added a method that allows users to enable and disable the dragbox interaction.

We've also begun to deprecate functions. Although we are marking fields and methods as deprecated, they will remain in the codebase until Plottable reaches v2.0.0.
If you use a deprecated method, a warning like this will appear in the console:

![screen shot 2015-07-10 at 1 09 32 pm](https://cloud.githubusercontent.com/assets/7527733/8628327/e085ed74-2706-11e5-8b5c-f36da76a2ed3.png)


## Features

* `DragBoxLayer.enabled()` lets you easily turn the dragbox interaction on and off.  Disabling will not hide the drag box, but will prevent user input from changing it until it is enabled again. Check it out: http://jsfiddle.net/jksm96wh/
![screen shot 2015-07-10 at 1 27 08 pm](https://cloud.githubusercontent.com/assets/7527733/8628383/6a04b44a-2707-11e5-93c0-6e4b02a50c71.png)

## Deprecations

* `MILLISECONDS_IN_ONE_DAY` is deprecated.  Because of time zones, it is not a fixed quantity.
* `Formatters.relativeDate()` is deprecated as it is impossible to compute correctly without timezone data.
* `Axis.tickLength()` has been renamed to `Axis.innerTickLength()`, and is now marked as deprecated.
* `Axis.tickLength()` has been deprecated and is replaced by `Axis.innerTickLength()`

## Performance improvements
* We now cache CSS colors, to improve rendering speed on pages with multiple Plottable plots. If you need to update `Scales.Color`, you can use the `Plottable.Scales.Color.invalidateColorCache()` method.

## New API points
- `Plottable.Scales.Color.invalidateColorCache()` - Used for dynamic adjustment of CSS stylesheets prior to creating a new color scale.
- `DragBoxLayer.enabled()` - Used to enable / disable / freeze the `DragBoxLayer` without removing it from the page.
- `Axis.innerTickLength()` - Should now be used to change tick lengths on axes.

## Thank you

  * A very special thanks to **[@estas](https://github.com/estas)** for the **[PR](https://github.com/palantir/plottable/pull/2438)** that renamed tickLength to innerTickLength.  Congratulations are also in order, as this is the first external pull request that we've accepted. We're looking forward to seeing more!