## Features
### Extent setters on `SelectionBoxLayer`
Users can now set the position of a `SelectionBoxLayer` in data-space, by passing in data values instead of pixel positions:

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
* In `bottom` orientation `TimeAxis`, `TickLabel`s become visible when `tickLabelPoistion` is set to `center`.
([#2725](https://github.com/palantir/plottable/issues/2725))