# API Changes

## `Scales.ModifiedLog`
* The `showIntermediateTicks()` endpoint has been removed. To exercise more control over which ticks are displayed, assign a custom `TickGenerator` to the `Scale`.

## `Animators.Rect` / `Animators.MovingRect`
* `Animators.Rect` and `Animators.MovingRect` has been removed

## `SymbolFactories`
* The type `StringAccessor` has been removed

# UMD
Plottable now uses the [Universal Module Definition](https://github.com/umdjs/umd/) API, so it should work with AMD and CommonJS.