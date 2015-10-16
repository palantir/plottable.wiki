Plottable users can now select `Components` from a table, using the `componentAt()` endpoint.  `Axes.Category` now render top-down instead of bottom-up.

## Features
### `componentAt()` on `Table`
Users can now get the `Component` at a given row and column index in a `Table` using `componentAt()`:
```Typescript
public componentAt(rowIndex: number, columnIndex: number): Component;
```
This method returns `null` if no `Component` exists at the specified position.

Try it out: http://jsfiddle.net/o0gqk349/

## Bug Fixes
* `Axes.Category` in the vertical orientation now render the text from top to bottom to match the rendering direction of `XYPlot`s ([#2863](https://github.com/palantir/plottable/pull/2863))
