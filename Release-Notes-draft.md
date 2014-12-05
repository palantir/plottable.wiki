Good afternoon,

Today's release adds hover interactivity to stacked area plots, and features some updates to improve the consistency of our API. Read on for more details.

## Features
`Interaction.Hover` now works with `Plot.StackedArea`. Note that, as for `Plot.StackedBar`, the original data value will be returned, not the stacked value.

## Bugfixes

## API Breaking Changes
### Removal of default projectors
Previously, most `Plot`s were packaged with default projectors that looked for "x" and "y" attributes on the data. Essentially, the following lines were run when a `Plot` was constructed:
```Javascript
plot.project("x", "x", xScale);
plot.project("y", "y", yScale);
```
While sometimes convenient, the default accessors would sometimes return undefined or invalid data. Their presence made it difficult for the Plottable code to reason about when the user had completed setting up a `Plot` and it was safe to autodomain the scales or calculate the stacking offsets. Rather than try to reason about if a given projector was valid (a tricky problem if, for instance, the user meant to plot `null` or `undefined` values), we now operate under the assumption that if the user calls `project()`, the resulting projector is valid.

Similarly, the default `value` projector has been removed from `Plot.Pie`.

### DeselectAll
* The deselectAll() function has been removed from AbstractBarPlots.  The function's intention was to remove the 'selected' class from all bars in the plot, but it has been removed for the same reason that selectBar has been removed.  The idea of deselectAll can be drawn from getAllBars().

### Typescript API Breaks
* StackedArea plot no longer extends from Stacked plot instead extending from Area plot.

## Other notes
* After discussion, we have decided to place an underscore before any unexposed variables (protected / private).  This is to warn the user that they should not be using any underscored functions or variables when using the library, and that using such can be prone to behavior that you may not expect / refactors on our end that can break your code silently.  Please use such variables/functions with extreme caution.

## Upgrade Instructions
* In the usual case, you would be using the accessor as aligned to your data, but if you were using the default accessors for xyPlots, then you will need to make these 2 calls above the renderTo step:
```
plot.project("x", "x", xScale);
plot.project("y", "y", yScale);
```
* For piePlots, as the default "value" accessor has been removed, if you were using the default accessor, please add the line:
```
plot.project("value", "value");
```
* If you were using deselectAll(), please replace with the following line:
```
barPlot.getAllBars().attr("selected", false);
```

## Future Changes
* We are planning to lighten up the plot constructors by having them take 0 arguments.  The xScale and yScale arguments to the plot are essentially redundant since they will be applied during the relevant project calls, meaning that the constructor arguments are not too useful.

* New text library?

### Release Song