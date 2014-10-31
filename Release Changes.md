# 0.35.0

## Features
* `Interaction.Key` now can listen for multiple keys; use `Interaction.Key.on(keycode, callback)` to assign new callbacks.
* baseline getter has been added to the bar plot API, retrieving the baseline data value for the bar plot.
* `Plottable.Config.SHOW_WARNINGS` flag determines if Plottable warnings should be logged in a console.

## Bugfixes
* Points from outside of `Scale.Ordinal`'s domain are not rendered.

## API Breaks
* `Interaction.Key`'s constructor no longer takes in a key code.
* `Interaction.Key.callback()` has been removed in favor of `Interaction.Key.on()`, which allows registration of callbacks to different keys.
* The 'onlyShowUnchanged' parameter in various formatters has been removed in favor of using an IntegerTickGenerator on Quantitative Scales.

## Upgrade Instructions

## Future Changes
