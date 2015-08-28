This release includes `DragLineLayer`s, which are similar to  `GuideLineLayer`s but have the added ability to be dragged. You can now pass in DOM Elements to renderTo().  We are also releasing the first step in incremental progress on a new plot: `Plots.Wheel`.

## Features
### `DragLineLayer`
![screen shot 2015-08-28 at 2 35 19 pm](https://cloud.githubusercontent.com/assets/1440449/9557735/4846b666-4d93-11e5-8574-8c55b1023564.png)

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

Try it here: http://jsfiddle.net/82wugm84/

### Basic support for Plots.Wheel

`Plots.Wheel` is an incremental feature, and is not complete.  We have several improvements planned, and our progress can be followed here: [#2612](https://github.com/palantir/plottable/issues/2612)

`Plots.Wheel` will look similar to a nested `Plots.Pie`.  However, it will behave more like `Plots.Rectangle`. `Plots.Wheel` uses two scales, and areas defined by the two scales can be `fill`ed based on some attribute. 

The `r` direction on a `Plots.Wheel` moves outward from the center of the wheel.
The 't' direction wraps around the `Plots.Wheel`, starting at vertical and moving clockwise.


A sector is defined by `t`, `t2`, `r`, and `r2`:
```Typescript
t<T>(t?: number | Accessor<number> | T | Accessor<T>, scale?: QuantitativeScale<T>)
t2<T>(t2?: number | Accessor<number> | T | Accessor<T>)
r<R>(r?: number | Accessor<number> | R | Accessor<R>, scale?: QuantitativeScale<R>)
r2<R>(r2?: number | Accessor<number> | R | Accessor<R>)
```

Please note that currently we only support Scales.QuantitativeScale as Scale for `t` and `r`.

Try it here: http://jsfiddle.net/ztsai/q791crmc/


## Bugfixes