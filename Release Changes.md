# v0.40.0

## Features
* Plot.HorizontalBar and Plot.VerticalBar have been merged into a single class Plot.Bar, which is what used to be Plot.AbstractBarPlot.  In order to choose between the two, an additional parameter has been added to the Plot.Bar constructor specifying if the Bar plot is vertical (If the parameter is true, a VerticalBar plot will be constructed.  Otherwise, a HorizontalBar plot will be constructed).  As a result the classes Plot.Horizontal and Plot.Vertical have been deprecated.

## Bugfixes

## API Breaks

### Typescript API Breaks

## Other notes
* After the merge of Plot.HorizontalBar and Plot.VerticalBar, barAlignment for BarPlots now only use "left", "center", "right" as the alignment choices regardless of the Bar plot orientation.  VerticalBar plot and HorizontalBar plot have been unaffected but they have been deprecated.

## Upgrade Instructions

## Future Changes

### Release Song
