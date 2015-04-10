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
* `Component.Group` now behaves as though it's not there during layout. Essentially, `Group` will behave with the combined effect of each of its constituent `Component`s added to that cell individually ([#1791](https://github.com/palantir/plottable/issues/1791)).

## API-Breaking Changes
* `Interaction.Click`'s `callback` setter has been replaced with an `onClick` getter/setter API.

## Typescript API-Breaking Changes

## Other notes

## Upgrade Instructions
* In places where you are using `clickInteraction.callback(callback)`, this should be replaced with `clickInteraction.onClick(callback)`.

## Future Changes

### Release Song