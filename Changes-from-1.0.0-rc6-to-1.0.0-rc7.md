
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
- `DEFAULT_START_DELAY_MILLISECONDS` -> DELETED (privatized)
- `DEFAULT_STEP_DURATION_MILLISECONDS` -> DELETED (privatized)
- `DEFAULT_ITERATIVE_DELAY_MILLISECONDS` -> DELETED (privatized)
- `DEFAULT_MAX_TOTAL_DURATION_MILLISECONDS` -> DELETED (privatized)
- `DEFAULT_EASING_MODE` -> DELETED (privatized)
- `Animators.Plot` -> `Animator`
- `Animators.Base` -> `Animators.Easing`