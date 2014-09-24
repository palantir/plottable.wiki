**[Associated discussion thread](https://github.com/palantir/plottable/issues/1095)**

Ideally, all `Interaction`s should have similar APIs for using them, and a given type `Interaction` should work with a variety of components. Example:

```Javascript
var h = new Plottable.Interaction.Hover();
h.onHover(someSortOfCallback);
``` 
after which
```Javascript
legend.registerInteraction(h);
```
,
```Javascript
barPlot.registerInteraction(h);
```
or
```Javascript
scatterPlot.registerInteraction(h);
```
should all automatically do the right thing for the associated `Component`. The user should not be able to attach the same `Interaction` to multiple `Component`s, to avoid an `Interaction` having multiple targets to listen to.

##Example Use Case / "Workflow"
```Typescript
var barClick = new Plottable.Interaction.Click();
barClick.onClick(function (bar: d3.selection, data: any) {
  if (bar != null) {
    drawTooltip(bar);
  }
});
barPlot.registerInteraction(barClick);
```

##Associated Interfaces
One idea is for Interactions to have associated interfaces. Take, for example, a hypothetical `Interaction.Hover`, which would have an associated interface
```Typescript
export interface Hoverable {
  getHovered: (p: Point) => HoverData;
}

export interface HoverData {
  tooltipTarget: D3.Selection;
  data: any;
}
```
`Component`s with a defined behavior on hover would implement `Hoverable`:
```Typescript
public class Legend implements Hoverable {
  ...
  public getHovered(p: Point) {
    ...
    return {
      tooltipTarget: legendEntry,
      data: legendEntry.data()
    };
  }
  ...
}
```
```Typescript
public class Scatter extends Abstract.Plot implements Hoverable {
  ...
  public getHovered(p: Point) {
    var closestPoint = getClosestPoint(p);
    return {
      tooltipTarget: closestPoint,
      data: closestPoint.data()
    };
  }
  ...
}
```

The difficulty here is finding a signature for the method in the interface that is sufficiently general. One possibility is that instead of *implementing* `Hoverable`, `Component`s would *have a* `HoverHandler` (or `InteractionHandler.Hover`). This allows `Component`s to subclass the handler as necessary for their specific use case, and for users to override the default handler behavior with custom handlers.