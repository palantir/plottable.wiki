Plottable users can now select `Components` from a table, using the `componentAt()` endpoint. `Axes.Category` now render top-down instead of bottom-up. In addition, `InterpolatedColorLegend`s have received a slight visual adjustment to their padding.

## Features
### `componentAt()` on `Table`
Users can now get the `Component` at a given row and column index in a `Table` using `componentAt()`:
```Typescript
public componentAt(rowIndex: number, columnIndex: number): Component;
```
This method returns `null` if no `Component` exists at the specified position.

Try it out: http://jsfiddle.net/o0gqk349/

### Padding on `InterpolatedColorLegend`

![](https://cloud.githubusercontent.com/assets/7527733/10470702/ffc2fa94-71c3-11e5-8d82-1f8ca47fc340.png)

Padding on `InterpolatedColorLegend`s has been increased so that there will be more space between the `Legends` and other `Component`s in a `Table`. On vertical `InterpolatedColorLegend`s, the top and bottom padding was removed, and the legend will now take up the full height of its parent container.

## Bug Fixes
* `Axes.Category` in the vertical orientation now render the text from top to bottom to match the rendering direction of `XYPlot`s ([#2863](https://github.com/palantir/plottable/pull/2863))
