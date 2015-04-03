# v0.51.0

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
* Usage of symbols on IE now will have their stroke / stroke-width as by user expectation.

## API-Breaking Changes
* `Interaction.Click`'s `callback` setter has been replaced with an `onClick` getter/setter API.
* The `SymbolGenerators` module has been renamed to `SymbolFactories` as `SymbolFactories` is much more concise.  Thus, usage of the `SymbolFactories` will be like `Plottable.SymbolFactories.square()`
* The `d3Symbol` SymbolFactory endpoint has been expanded out into its own shapes.
* SymbolFactories are now functions that take in a size denoting the side length of a square to draw the symbol in and returns the string as denoted by the following signature
```typescript
(symbolSize: number) => string
```
* `Legend`s `symbolGenerator` API has been reworked into `symbolFactoryAccessor` which takes in an accessor function that returns a `SymbolFactory`.  Thus, it has the following signature:
```typescript
public symbolFactoryAccessor((datum: any, index: number) => SymbolFactory)
```

## Typescript API-Breaking Changes

## Other notes

## Upgrade Instructions
* In places where you are using `clickInteraction.callback(callback)`, this should be replaced with `clickInteraction.onClick(callback)`.
* Instead of using the `d3Symbol` SymbolFactory, one of the following endpoints should be chosen instead:
```typescript
Plottable.SymbolFactories.square();
Plottable.SymbolFactories.circle();
Plottable.SymbolFactories.diamond();
Plottable.SymbolFactories.cross();
Plottable.SymbolFactories.triangleUp();
Plottable.SymbolFactories.triangleDown();
```

## Future Changes

### Release Song