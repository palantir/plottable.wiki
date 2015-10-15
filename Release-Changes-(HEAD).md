
## Features
### `componentAt()` on `Table`
Users can now get the `Component` at a given row and column index in a `Table` using `componentAt()`:
```Typescript
public componentAt(rowIndex: number, columnIndex: number): Component;
```
This method returns `null` if no `Component` exists at the specified position.

Try it out: http://jsfiddle.net/o0gqk349/

## Bug Fixes
* `Axes.Category` in the vertical orientation now renders the text from top to bottom to mirror how `XYPlot`s render ([#2863](https://github.com/palantir/plottable/pull/2863))
