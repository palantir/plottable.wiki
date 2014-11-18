# v0.37.0

## Features
* getAllBars() has been implemented for AbstractBarPlots.  When called, getAllBars() will return a D3.Selection that contains all the bars in that particular plot.  This may be useful when one wants to affect all the bars at once through an interaction.

## Bugfixes
BarHoverInteraction no longer exists.

## API Breaks

### Typescript API Breaks

## Other notes

## Upgrade Instructions
If you were using BarHoverInteraction, you should instead attach a HoverInteraction onto an AbstractBarPlot like so:
```
var hoverInteraction = new Plottable.Interaction.Hover();
barPlot.registerInteraction(hoverInteraction);
hoverInteraction.onHoverOver(hoverOverCallback);
hoverInteraction.onHoverOut(hoverOutCallback);
```

## Future Changes
