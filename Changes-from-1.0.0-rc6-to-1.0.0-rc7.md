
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

## Animator
- `Animators.Base.iterativeDelay()` -> `Animators.Base.stepDelay()`
- `Animators.Base.easing()` -> `Animators.Base.easingMode()`
- `Animators.Base.DEFAULT_START_DELAY_MILLISECONDS` -> DELETED 
- `Animators.Base.DEFAULT_STEP_DURATION_MILLISECONDS` -> DELETED 
- `Animators.Base.DEFAULT_ITERATIVE_DELAY_MILLISECONDS` -> DELETED 
- `Animators.Base.DEFAULT_MAX_TOTAL_DURATION_MILLISECONDS` -> DELETED 
- `Animators.Base.DEFAULT_EASING` -> DELETED 
- `Animators.Plot` (interface) -> `Animator` (interface)
- `Animators.Base` -> `Animators.Easing`

## `Scales.InterpolatedColor`
- `Scales.InterpolatedColor.colorRange()` -> `Scales.InterpolatedColor.range()`
- `new Scales.InterpolatedColor(colorRange, scaleType)` -> `new Scales.InterpolatedColor(scaleType)` Use `.range()` after construction to achieve the same behavior