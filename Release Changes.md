# 0.36.0

## Features
`Interaction.Hover` has been enabled for `Plot.Line` and `Plot.Area`. The algorithm returns the closest point within a close range of the cursor. As `Line`s and `Area`s feature one DOM element for all the data (as opposed to one DOM element per datum, like in `Plot.Scatter`), a `<circle class="hover-target">` selection will be returned as part of the `HoverData`; this circle will be centered on the hovered-over point.

Label Padding

Ordinal Scale Reverse
XY-Plots that utilize an Ordinal Scale for the Y-Axis now are flipped so that labels are read top to bottom rather than bottom to top.  Below is an example where the left picture is before and the right is after this feature change:
![screen shot 2014-11-06 at 3 17 42 pm](https://cloud.githubusercontent.com/assets/1448299/4945769/298d61d6-660b-11e4-8b18-3b7b17903e5a.png)

Color CSS

## Bugfixes

## API Breaks

### Typescript API Breaks

## Upgrade Instructions

## Future Changes
