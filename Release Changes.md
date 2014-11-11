# 0.36.0

## Features
`Interaction.Hover` has been enabled for `Plot.Line` and `Plot.Area`. The algorithm returns the closest point within a close range of the cursor. As `Line`s and `Area`s feature one DOM element for all the data (as opposed to one DOM element per datum, like in `Plot.Scatter`), a `<circle class="hover-target">` selection will be returned as part of the `HoverData`; this circle will be centered on the hovered-over point.

Label Padding

Ordinal Scale Reverse

Color CSS

## Bugfixes

## API Breaks

### Typescript API Breaks

## Upgrade Instructions

## Future Changes
