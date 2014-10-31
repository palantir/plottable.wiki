# 0.35.0

## Features
* `Interaction.Key` now can listen for multiple keys; use `Interaction.Key.on(keycode, callback)` to assign new callbacks.
* baseline getter has been added to the bar plot API, retrieving the baseline data value for the bar plot.
* `Plottable.Config.SHOW_WARNINGS` flag determines if Plottable warnings should be logged in a console.
* An 'IntegerTickGenerator' has been added to only return the integers from the default ticks methods on quantitative scales.
* `automaticallyAdjustYScaleOverVisiblePoints` sets the automatic domain adjustment over visible points for y scale, when x scale domain has been changed. The adjustment is performed immediately after a call. It disables `scale.autoDomain`.
* `automaticallyAdjustXScaleOverVisiblePoints` same thing as above.
* `showAllData` adjusts both domains' extents to show all datasets. This call does not override auto domain adjustment behavior over visible points.
* `HoverData` now includes a list of pixel positions corresponding to hovered-over elements.
* Bars that reside on top of an axis that is not bound to an ordinal scale with rangeType set to 'bands' now come with a default bar width.  For quantitative scales, the width is some percentage of the closest distance between any two points.  For ordinal scales in 'points' mode, the width is a percentage of the inner/outer padding between bars

## Bugfixes
* Points from outside of `Scale.Ordinal`'s domain are not rendered.

## API Breaks
* `Interaction.Key`'s constructor no longer takes in a key code.
* `Interaction.Key.callback()` has been removed in favor of `Interaction.Key.on()`, which allows registration of callbacks to different keys.
* The 'onlyShowUnchanged' parameter in various formatters has been removed in favor of using an IntegerTickGenerator on Quantitative Scales.

### Typescript API Breaks
* 'StackedBarPlot' no longer extends from 'StackedPlot'.  It now extends from 'AbstractBarPlot'.

## Upgrade Instructions
* If one was previously relying on the 'onlyShowUnchanged' parameter to only show integer strings on an axis, they should instead use an IntegerTickGenerator on the QuantitativeScale associated with that axis.
* Formatters relying on the `onlyShowUnchanged` parameter should be adjusted to use custom `TickGenerator`s on the associated scales. For example:
```Javascript
xAxis.formatter(Plottable.Formatters.fixed(0, false)); // only shows integers
```
becomes
```Javascript
xScale.tickGenerator(Plottable.TickGenerators.intervaltickGenerator(1));
```
* If one relied on 'StackedBarPlot' extending from 'StackedPlot', change the reliance to be on AbstractBarPlot or just name the variable type StackedBarPlot explicitly.
* Update all uses of `Interaction.Key` as follows:
```Javascript
var kI = new Plottable.Interaction.Key(65).callback(<function>); // OLD VERSION
var kI = new Plottable.Interaction.Key().on(65, <callback>); // NEW VERSION
```

## Future Changes
