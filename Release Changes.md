# 0.36.0

## Features
###Interaction.Hover for Line and Area plots
`Interaction.Hover` has been enabled for `Plot.Line` and `Plot.Area`. The algorithm returns the closest point within a close range of the cursor. As `Line`s and `Area`s feature one DOM element for all the data (as opposed to one DOM element per datum, like in `Plot.Scatter`), a `<circle class="hover-target">` selection will be returned as part of the `HoverData`; this circle will be centered on the hovered-over point.

###Label Padding
You can now use `Label.padding(padAmount)` to the set the padding on a `Label`. Padding is the amount of pixels of blank space surrounding the text for the `Label`, which can help in separating the `Label` from adjacent `Component`s.

###Ordinal Scale Reverse
`Plot`s that utilize a `Scale.Ordinal` for the Y-Axis now are flipped so that labels are read top-to-bottom rather than bottom-to-top. Before:
![screen shot 2014-10-13 at 12 42 18 pm](https://cloud.githubusercontent.com/assets/1440449/4619204/8621f53a-5312-11e4-8482-1ea5ec576e0a.png)
Now:
![screen shot 2014-11-10 at 7 35 43 pm](https://cloud.githubusercontent.com/assets/1440449/4988018/d12a94ce-6910-11e4-8fc1-96b112e8108c.png)


###Color CSS
It is now possible to initialize the default colors used in `Scale.Color` through CSS. For example:
```CSS
.plottable-colors-0 {
  background-color: #ABCDEF;
}
```
will set the first Plottable color to `#ABCDEF` instead of `Plottable.Core.Colors.INDIGO` (the current default). The class `plottable-colors-{{k}}` can be used to set the `k+1`th color to the value specified in `background-color`.

**IMPORTANT**: The colors are read from CSS at the time the `Scale.Color` is instantiated, meaning that further changes to the CSS classes will not be registered unless the `Scale.Color` is regenerated.

## Bugfixes

## API Breaks

### Typescript API Breaks

## Other notes
The extra `plottable-dev.d.ts` file has been removed.

## Upgrade Instructions

## Future Changes
