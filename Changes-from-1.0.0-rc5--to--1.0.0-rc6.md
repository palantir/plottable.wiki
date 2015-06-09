# API Changes

## `Scales.ModifiedLog`
* The `showIntermediateTicks()` endpoint has been removed. To exercise more control over which ticks are displayed, assign a custom `TickGenerator` to the `Scale`.

## `Animators.Rect` / `Animators.MovingRect`
* `Animators.Rect` and `Animators.MovingRect` has been removed

## `SymbolFactories`
* The type `StringAccessor` has been removed

## `Component`
* The `_element` instance variable has been made private.
* The `_content` instance variable has been made private.

## `Plot`
* The `_datasetToDrawer` instance variable has been made private.
* The `_attrBindings` instance variable has been made private.
* The `_attrExtents` instance variable has been made private.

## `Plots.Bar`
* The `_DEFAULT_WIDTH` static variable has been removed.

## `Plots.StackedArea`
* The `_wholeDatumAttributes` protected function has been removed.

# UMD
Plottable now uses the [Universal Module Definition](https://github.com/umdjs/umd/) API, so it should work with AMD and CommonJS.