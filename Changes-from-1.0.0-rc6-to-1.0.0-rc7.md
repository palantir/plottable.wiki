
# API Changes

## Axes
- `Axis.gutter()` -> `Axis.margin()`
- `new Plottable.Axis(scale, orientation, formatter)` -> `new Plottable.Axis(scale, orientation)`. Use `.formatter()` for old behavior

## `Utils.DOM`
- `getBBox()` -> `elementBBox()`
- `getParsedStyleValue()` -> REMOVED 
- `isSelectionRemovedFromSVG()` -> REMOVED
- `getElementWidth()` -> `elementWidth()`
- `getElementHeight()` -> `elementHeight()`
- `getSVGPixelWidth()` -> REMOVED
- `getBoundingSVG()` -> `boundingSVG()`
- `getUniqueClipPathId()` -> `generateUniqueClipPathId()`