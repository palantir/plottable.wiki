# v0.52.0

## Features
### `Interaction.Click` Restructured
* `Interaction.Click` has been restructured to the new `Interaction` architecture, so that it does not use a concept of a hitBox and reported coordinates are done by `Interaction` translation.

Example Usage:
```typescript
var click = new Plottable.Interaction.Click().onClick(function(p){
    var closestPlotData = scatterPlot.getClosestPlotData(p);
    closestPlotData.selection.attr("fill", "blue");
});
    
scatterPlot.registerInteraction(click);
```

## Bugfixes

## API-Breaking Changes
* `Interaction.Click`'s `callback` setter has been replaced with an `onClick` getter/setter API.

## Typescript API-Breaking Changes

## Other notes

## Upgrade Instructions
* In places where you are using `clickInteraction.callback(callback)`, this should be replaced with `clickInteraction.onClick(callback)`.

## Future Changes

### Release Song