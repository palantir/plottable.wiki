# 0.36.0

## Features
`Interaction.Hover` has been enabled for `Plot.Line` and `Plot.Area`. The algorithm returns the closest point within a close range of the cursor. As `Line`s and `Area`s feature one DOM element for all the data (as opposed to one DOM element per datum, like in `Plot.Scatter`), a `<circle class="hover-target">` selection will be returned as part of the `HoverData`; this circle will be centered on the hovered-over point.

###Label Padding
You can now use `Label.padding(padAmount)` to the set the padding on a `Label`. Padding is the amount of pixels of blank space surrounding the text for the `Label`, which can help in separating the `Label` from adjacent `Component`s.

###Ordinal Scale Reverse
`Plot`s that utilize a `Scale.Ordinal` for the Y-Axis now are flipped so that labels are read top-to-bottom rather than bottom-to-top. Before:
![screen shot 2014-10-13 at 12 42 18 pm](https://cloud.githubusercontent.com/assets/1440449/4619204/8621f53a-5312-11e4-8482-1ea5ec576e0a.png)
Now:
![screen shot 2014-11-10 at 7 35 43 pm](https://cloud.githubusercontent.com/assets/1440449/4988018/d12a94ce-6910-11e4-8fc1-96b112e8108c.png)


###Color CSS
The default color scale now computes its range from CSS.  Using CSS classes 'plottable-colors-{{k}}' where k is the corresponding color starting from 0, the color scale will use the background-color attribute to compute its range of colors until it finds the first class that returns a transparent background-color attribute.  Because of this change, one can override the corresponding plottable-colors classes to have these colors be transferred to the default ColorScale colors.

In accordance with this change, plots that have default starting colors now use the first color in the default Color Scale's range rather than Plottable.Core.Colors.INDIGO.

Please note that the color computation is done when a Color Scale is instantiated, meaning that if the relevant CSS attribute is updated dynamically, the Color Scale will need to be regenerated to pick up the attribute change.

## Bugfixes

## API Breaks

### Typescript API Breaks

## Upgrade Instructions

## Future Changes
