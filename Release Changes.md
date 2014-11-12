# v0.37.0

## Features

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
