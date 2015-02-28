# v0.46.0

## Features
### `onMouseDown()` and `onMouseUp()` added to `Dispatcher.Mouse`
Users can now register callbacks to `Dispatcher.Mouse` to be called when `mousedown` and `mouseup` events occur, using `onMouseDown()` and `onMouseUp()`:
```Javascript
var md = Plottable.Dispatcher.Mouse.getDispatcher(svgElement);
var downCallback = function(point) {
  // do something with the point on mousedown
};
var upCallback = function(point) {
  // do something with the point on mouseup
};
md.onMouseDown("callbackKey", downCallback);
md.onMouseUp("callbackKey", upCallback);
...
md.onMouseDown("callbackKey", null); // to remove the callback
md.onMouseUp("callbackKey", null); // to remove the callback
```

## Bugfixes

* When `Axis.Category` labels are rotated, the text wrapping that is applied is far less aggressive than before. ([#1526](https://github.com/palantir/plottable/issues/1526)).
* Right oriented `Axis.Category` respects tick marks now. ([#1646](https://github.com/palantir/plottable/issues/1646)).
* `Scale.Time` no longer locks up if both ends of the domain are set to the same value ([#1689](https://github.com/palantir/plottable/issues/1689)).

## API-Breaking Changes

## Other notes

## Upgrade Instructions

## Future Changes

### Release Song
