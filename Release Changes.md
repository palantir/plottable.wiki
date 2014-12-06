# v0.38.0

## Features
* StackedArea plots now have HoverInteraction enabled.

## Bugfixes

## API Breaks
* Default accessors have been removed.  For xyPlots, there used to be the default accessors "x" and "y" that will key into your data to plot onto the "x" and "y" aspects respectively.  This hurt us architecturally as these accessors can easily return us invalid / undefined data, meaning we don't good knowledge about when the accessors are ready.  Also, we don't think these defaults are even necessarily correct defaults.  Ultimately we decided to remove the defaults so that we can deal with the easier problem of "are the accessors set?" rather than "are the valid accessors set?". The same can be said for piePlots and the "value" accessor.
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
barPlot.getAllBars().classed("selected", false);
```

## Future Changes
* We are planning to lighten up the plot constructors by having them take 0 arguments.  The xScale and yScale arguments to the plot are essentially redundant since they will be applied during the relevant project calls, meaning that the constructor arguments are not too useful.

### Release Song
[Naaa na na na na na naa naaa](https://www.youtube.com/watch?v=jpFFzWPzA2c)

***

# v0.39.0

## Features
* The foreground, background, and hitBox containers have been exposed through getters on components.  This is to hopefully ease users if they wanted to create their own custom interactions.

## Bugfixes

## API Breaks

### Typescript API Breaks

## Other notes

## Upgrade Instructions

## Future Changes

### Release Song
