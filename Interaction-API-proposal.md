**[Associated discussion thread](https://github.com/palantir/plottable/issues/1095)**

Ideally, all `Interaction`s should have similar APIs for using them, and a given type of `Interaction` should work with a variety of components. Example:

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

##Handlers
The user can attach `Handler`s to `Interaction`s to customize their behavior for certain circumstances. A `Handler` is a callback attached to an `Interaction` that is passed information from the `Interaction` and uses it to execute custom user behavior. For example, a `Handler` on a `Interaction.Click` might be passed the data corresponding to the clicked object, as well as the pixel position of the click so it can draw custom animations.

Example use case:
```Typescript
class DragBox extends Interaction {
  ...
  /**
   * Attaches a callback to be called when a drag starts.
   */
  public onDragStart(cb: DragBoxHandler);

  /**
   * Attaches a callback to be called when a drag ends.
   */
  public onDragEnd(cb: DragBoxHandler);
  ...
}
```

`DragBoxHandler` itself might be passed a variety of information:
```Typescript
export interface DragBoxHandler {
  (start: Point, end: Point,
    selectedElements: D3.Selection,
    selectedData: any[]): null
}
```

Questions: How are default `Handler`s implemented? Is there a custom type of `Handler` for each class, and a method that can be called to spawn them?

##Example Use Case / "Workflow"
```Typescript
var barClick = new Plottable.Interaction.Mouse();
var clickHandler = function (bar: d3.selection, data: any) {
  if (bar != null) {
    drawTooltip(bar);
  }
};
barClick.onClick(clickHandler);
var doubleClickhandler = function(bar: d3.selection, data: any) {
  clearAllSelections();
}
barClick.onDblClick(doubleClickHandler);
barPlot.registerInteraction(barClick);
```