# 0.36.0

## Features
`Interaction.Hover` has been enabled for `Plot.Line` and `Plot.Area`. The algorithm returns the closest point within a close range of the cursor. As `Line`s and `Area`s feature one DOM element for all the data (as opposed to one DOM element per datum, like in `Plot.Scatter`), a `<circle class="hover-target">` selection will be returned as part of the `HoverData`; this circle will be centered on the hovered-over point.

###Label Padding
A `padding()` API has been added to Labels that allow the user to get and set the padding on a Label.  Padding is the amount of pixels surrounding the text for the label.  This can help resolve issues where a Label is crushed between two other components and a padding is desired so the text is not as crushed.

###Ordinal Scale Reverse
XY-Plots that utilize an Ordinal Scale for the Y-Axis now are flipped so that labels are read top to bottom rather than bottom to top.  Below is an example where the left picture is before and the right is after this feature change:
![screen shot 2014-11-06 at 3 17 42 pm](https://cloud.githubusercontent.com/assets/1448299/4945769/298d61d6-660b-11e4-8b18-3b7b17903e5a.png)

###Color CSS
The default color scale now computes its range from CSS.  Using CSS classes 'plottable-colors-{{k}}' where k is the corresponding color starting from 0, the color scale will use the background-color attribute to compute its range of colors until it finds the first class that returns a transparent background-color attribute.  Because of this change, one can override the corresponding plottable-colors classes to have these colors be transferred to the default ColorScale colors.

In accordance with this change, plots that have default starting colors now use the first color in the default Color Scale's range rather than Plottable.Core.Colors.INDIGO.

Please note that the color computation is done when a Color Scale is instantiated, meaning that if the relevant CSS attribute is updated dynamically, the Color Scale will need to be regenerated to pick up the attribute change.

## Bugfixes

## API Breaks

### Typescript API Breaks

## Upgrade Instructions

## Future Changes
