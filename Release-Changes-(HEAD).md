# v0.54.0
## Features
### `Interaction.Drag`
`Interaction.Drag` has been refactored. You can register for events with the following methods:
* `onDragStart(callback)`: The callback will be passed the starting point of the drag gesture.
* `onDrag(callback)`: The callback will be passed the starting point and current location of the drag gesture.
* `onDragEnd(callback)`: The callback will be passed the starting point and ending point of the drag gesture.

Try it out here: http://jsfiddle.net/fgns88L7/1/

### `Component.SelectionBoxLayer`
This `Component` draws a translucent box in the space it occupies. The bounds of the box can be set using the `bounds()` method:
```Typescript
bounds(newBounds: Bounds): SelectionBoxLayer;
```
A `Bounds` object is used to specify the location of the corners of the box:
```
/**
 * The corners of a box.
 */
export type Bounds = {
  topLeft: Point;
  bottomRight: Point;
}
```
The box can be shown or hidden using the `boxVisible()` method.

Note that the visible box does not necessarily occupy all of the space in the `SelectionBoxLayer`.

Try it out: http://jsfiddle.net/4pb2yw1y/
### `DragBoxLayer`
`DragBoxLayer` is a `Component` that can be used to add a drag-created selection-box. When placed in a cell in a `Table`, it draws a visible box when the user drags inside the 

Combine it with other `Component`s by putting them into a `Group`. Since this is a `Component` with a built-in `Interaction`, it is in the new `Component.Interactive` namespace.
```Javascript
var dragBoxLayer = new Plottable.Component.Interactive.DragBoxLayer();
var dragOnPlot = new Plottable.Component.Group([plot, dragBoxLayer]);
```
You can also register for events on `DragBoxLayer`:
* `onDragStart(callback)`
* `onDrag(callback)`
* `onDragEnd(callback)`
The callbacks passed to the above methods will be called with the current bounds of the drag box:
```Typescript
/**
 * The corners of a box.
 */
export type Bounds = {
  topLeft: Point;
  bottomRight: Point;
}
```
The bounds can also be queried or set using the `bounds()` call.

Finally, the drag box 

`DragBoxLayer` replaces `Interaction.DragBox`; see below for how to make the transition.

## Bugfixes
* `Interaction.Drag` now works under CSS transforms ([#1497](https://github.com/palantir/plottable/issues/1497)) and zooming in IE9 ([#1491](https://github.com/palantir/plottable/issues/1491)).

## API-Breaking Changes

## Typescript-only API-Breaking Changes

## Other notes

## Upgrade Instructions

### Release Song
