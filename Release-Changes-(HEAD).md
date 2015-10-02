## Features
### Cropped Rendering on `Plots.Line`
There is now a performance improvement option added on `Plots.Line` to only render lines that are shown on screen.

Try it out: http://jsfiddle.net/yxpq4uuv/7/

API Additions:
```typescript
/**
 * Gets if croppedRendering is enabled
 *
 * When croppedRendering is enabled, lines that will not be visible in the viewport will not be drawn.
 */
public croppedRenderingEnabled(): boolean;

/**
 * Sets if croppedRendering is enabled
 */
public croppedRenderingEnabled(croppedRendering: boolean): Plots.Line<X>;
```

## Bug Fixes
