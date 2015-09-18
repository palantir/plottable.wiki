This week Plottable is releasing a new API endpoint for setting the bounds of `SelectionBoxLayer`s in data space; this was previously only possible in pixel space.

We've also made bugfixes for `clipPath`s caused by URL changes. The center orientation on `Axes.Time` in the bottom orientation will now show all labels. The callbacks on `DragBoxLayer`s are properly removed when the `DragBoxLayer` is `destroy()`ed.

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
* `DragBoxLayer` properly disconnects from its callbacks when `destroy()`ed or `detach()`ed. Previously, the callbacks associated with the `DragBoxLayer` would still be called after it was removed ([#2553](https://github.com/palantir/plottable/issues/2553)).
* We were made aware of a bug where URL changes would cause a `clipPath` to stop working, and `Components` could extend out of their cell on a `Table`. `Component`s with `clipPath`s update their reference when re-rendering after the URL changes.  ([#2733](https://github.com/palantir/plottable/issues/2733)).
* In `bottom` orientation `TimeAxis`, `TickLabel`s are now visible when `tickLabelPosition` is set to `center`. Previously they were hidden.
([#2725](https://github.com/palantir/plottable/issues/2725))