## Features
### `DragLineLayer`
This subclass of `GuideLineLayer` has a built-in `Drag` `Interaction` that allows it to be repositioned by dragging. It has the following additional API points:

```Typescript
/**
 * Get/set the detection radius in pixels.
 */
public detectionRadius(): number;
public detectionRadius(detectionRadius: number): DragLineLayer<D>;

/**
 * Get/set the enabled status.
 */
public enabled(): boolean;
public enabled(enabled: boolean): DragLineLayer<D>;

/**
 * Add or remove callbacks.
 */
public onDragStart(callback: DragLineCallback<D>): DragLineLayer<D>;
public offDragStart(callback: DragLineCallback<D>): DragLineLayer<D>;

public onDrag(callback: DragLineCallback<D>): DragLineLayer<D>;
public offDrag(callback: DragLineCallback<D>): DragLineLayer<D>;

public onDragEnd(callback: DragLineCallback<D>): DragLineLayer<D>;
public offDragEnd(callback: DragLineCallback<D>): DragLineLayer<D>;
```

Try it out: http://jsfiddle.net/p0tovrz5/


###`renderTo()` works with DOM Elements

Previously, `renderTo()` only worked with strings identifying DOM Elements, or d3 selections. Now, `renderTo()` can be passed the DOM Element itself.

Try it here: http://jsfiddle.net/82wugm84/ (I don't know if we need this but I'm used to making fiddles)

### Basic support for Plots.Wheel

A sector is defined by `t`, `t2`, `r`, and `r2`:
```t<T>(startAngle?: number | Accessor<number> | T | Accessor<T>, scale?: QuantitativeScale<T>)```
```t2<T>(endAngle?: number | Accessor<number> | T | Accessor<T>)```
```r<R>(innerRadius?: number | Accessor<number> | R | Accessor<R>, scale?: QuantitativeScale<R>)```
```r2<R>(outerRadius?: number | Accessor<number> | R | Accessor<R>)```

Please note that currently we only support Scales.QuantitativeScale for `t` and `r`.
Try it here: http://jsfiddle.net/ztsai/q791crmc/


## Bugfixes