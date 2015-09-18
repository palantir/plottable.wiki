## Features
### Extent setters on `SelectionBoxLayer`
Before, the edges of a `SelectionBoxLayer` in data space can only be gotten through the appropriate getters.  However, it would be convenient if the edges of the `SelectionBoxLayer` can be set through the same means.  Thus, appropriate setters have been added to `SelectionBoxLayer`.

Note that `SelectionBoxLayer` now has an idea of modes.  If a user were to set the scale or extent last, then the box will be assumed to work in data space, whereas if a user were to set the bounds last, then the box will be assumed to work in pixel space.  This is important if users wanted the boxes to travel in accordance with scale changes.

API Changes:
```typescript
/**
 * Sets the data values backing the left and right edges of the box.
 */
xExtent(xExtent: (number | { valueOf(): number; })[]): SelectionBoxLayer;
/**
 * Sets the data values backing the top and bottom edges of the box.
 */
yExtent(yExtent: (number | { valueOf(): number; })[]): SelectionBoxLayer;
```

Try it out: http://jsfiddle.net/bluong63/ewga1des/

## Bug Fixes
* `DragBoxLayer` properly disconnects from its `Drag` `Interaction` when `destroy()`ed ([#2553](https://github.com/palantir/plottable/issues/2553)).
* `Component`s with `clipPath`s update their reference when re-rendering after the URL changes ([#2733](https://github.com/palantir/plottable/issues/2733)).
* In `bottom` orientation `TimeAxis`, `TickLabel`s become visible when `tickLabelPoistion` is set to `center`.(
([#2725](https://github.com/palantir/plottable/issues/2725))