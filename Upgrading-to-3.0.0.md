We are pleased to announce Plottable v3.0.0. Please follow the [Upgrading to 3.0.0](https://github.com/palantir/plottable/wiki/Upgrading-to-3.0.0) instructions for a full list of changes from 2.9.0, or read on for changes since rc.1.

# Features

## BarPlot barAlignment
BarPlot now exposes a `barAlignment("start" | "middle" | "end")` property that determines whether the `.x()` accessor defines the start, middle, or end of the bar being drawn.

BarPlot now also exposes a `barEnd()` that controls the width of the bar. This together with `barAlignment()` allows more direct control over the start and end coordinates for each bar and helps build histogram-like plots.

# Bugfixes

Fix performance regression on `XYPlot.entityNearest`; we also now use a quadtree to do entity detection which further enhances performance.


This is Release Candidate 1 for Plottable v3.0.0. Please read on for a list of changes in rc.1.

# Breaking changes

## CDN changes - rawgit.com no longer supported, cdnjs.com no longer supported

rawgit.com will no longer work as a CDN for newer versions of Plottable. We recommend using npm and webpack to bundle Plottable with your application. If that's not possible, you may use unpkg.com.

If on develop:
`https://rawgithub.com/palantir/plottable/develop/plottable.js` --> `//unpkg.com/plottable@latest/plottable.js`

If on a specific version:
`https://rawgithub.com/palantir/plottable/v3.0.0-beta.1/plottable.js` --> `//unpkg.com/plottable@v3.0.0-beta.1/plottable.js`

Similarly, we are no longer supporting **cdnjs.com** and it may break in the future. Use unpkg instead.

## Typescript: interfaces renamed

All Typescript interfaces now have an `I` prepended to them:

```ts
// old
var entity: Plottable.Entity... // no exported member Entity

// new
var entity: Plottable.IEntity
```

# Features

Add `Axis.tickLabelDataOnElement`, which gets the data value for a tick label. This allows users to implement behaviors based on interacting with a tick label:
```ts
clickInteraction.onClick((point, event) => {
  const dataValue = axis.tickLabelDataOnElement(event.target);

  console.log("clicked on value", dataValue);
}).attachTo(axis);
```

# Enhancements
* Improved SVG line renderer performance.
* Deferred rendering is now supported on canvas renderers.

# Bugfixes
Canvas renderer is no longer blurry on HiDPI displays.



This is the fourth in a series of beta releases for the next major revision of Plottable, v3.0.0. Please read on for a list of changes in beta.4, or track the [v3.0.0 milestone here](https://github.com/palantir/plottable/milestone/64).

# Features
### Canvas Line Plot
This release adds support for rendering Line Plot onto Canvas, supporting the `stroke`, `stroke-width`, and `opacity` properties:

![10 datasets, 10k points each](https://cloud.githubusercontent.com/assets/1079495/24059045/ba161b52-0b0a-11e7-974b-847740ddb2a1.png)

## enum objects
We've added enum objects for the following enums:

* Plottable.Animators.EaseName
* Plottable.AxisOrientation
* Plottable.XAlignment
* Plottable.YAlignment
* Plottable.Axes.TimeAxisOrientation
* Plottable.Axes.TierLabelPosition
* Plottable.Plots.CurveName
* Plottable.Renderer
* Plottable.Utils.Stacking.IStackingOrder

This makes it convenient to see what options are available in an enum and makes the code more readable: 

```ts
new Plottable.Axes.Category(scale, Plottable.AxisOrientation.right);
```

# API Changes

### Typescript: Minimum required version 2.1
Our `.d.ts` files now use the `keyof` operator which only exists on Typescript 2.1 and above. Upgrade to Typescript 2.1 to prevent compile errors.

### Typescript: Some methods now get/set string literal union types
`Plottable.Axes.Time.tierLabelPositions()`, `Plottable.Axes.Time.maxTimeIntervalPrecision()`, `Component.xAlignment()`, `Component.yAlignment()`, and `Plottable.RenderController.renderPolicy()` now get/set string literal union types that define exactly the set of acceptable strings. Typescript may throw errors in places that previously worked:

Old:
```ts
var xAlign = "left";
component.xAlignment(xAlign); // Argument of type 'string' is not assignable to parameter of type '"left" | "center" | "right"'.
```

New:
```ts
var xAlign: Plottable.XAlignment = "left";
// or
const xAlign = "left";

component.xAlignment(xAlign);
// or
component.xAlignment("left");
```

### `Plottable.Components.Alignment` renamed
* Plottable.Components.Alignment.TOP -> Plottable.YAlignment.top
* Plottable.Components.Alignment.CENTER -> Plottable.YAlignment.center or Plottable.XAlignment.center
* Plottable.Components.Alignment.BOTTOM -> Plottable.YAlignment.bottom
* Plottable.Components.Alignment.LEFT -> Plottable.XAlignment.left
* Plottable.Components.Alignment.RIGHT -> Plottable.XAlignment.right

### `Plottable.RenderController.Policy` enum members camelCased
* Policy.IMMEDIATE -> Policy.immediate
* Policy.ANIMATION_FRAME -> Policy.animationFrame
* Policy.TIMEOUT -> Policy.timeout

### `Plottable.Plots.Bar.ORIENTATION_VERTICAL` and `ORIENTATION_HORIZONTAL` renamed
* Plottable.Plots.Bar.ORIENTATION_VERTICAL -> Plottable.Plots.BarOrientation.vertical
* Plottable.Plots.Bar.ORIENTATION_HORIZONTAL -> Plottable.Plots.BarOrientation.horizontal

### Remove Component Box API
`Component`'s `.bounding-box` element has been removed. Use the `.element()` method to get the DOM element that bounds a Component.

`Component`'s `.background-fill` element has been removed. This was added so users could add a background color using CSS chart. Instead, style the `.component` selector.

Old:
```css
#myChart .background-fill {
  fill: "red";
}
```

New:
```css
#myChart .component {
  background-color: "red";
}
```

# Bugfixes

* We now explicitly include `@types/d3` as an npm dependency. Previously users needed to manually install `@types/d3` when installing Plottable since we expose d3 types in our public API; this should now be installed automatically.
* Calling `plot.selections()` on a Canvas Plot will return null instead of throwing an error.

This is the third in a series of beta releases for the next major revision of Plottable, v3.0.0. Please read on for a list of changes in beta.3, or track the [v3.0.0 milestone here](https://github.com/palantir/plottable/milestone/64).

# HTML Components

Previously, Components only understood SVG elements and had to be rendered to an SVG. This release allows Components to work with generic HTML elements, opening the way for more improvements such as canvas rendering. This introduces the following breaking changes:

## [ACTION REQUIRED] `.renderTo()` only accepts HTML elements

Components now must `.renderTo()` an HTML element, **not an `<svg>`**. All users will need to modify the element they are passing to `.renderTo()` (or `.anchor()`) appropriately. 

```html
old:
<svg width="300" height="300"></svg>

new:
<div style="width: 300px; height: 300px"></div>
```

In SVG you could use the `width=` and `height=` attributes; in HTML please use CSS to size the chart appropriately.

### Other changes

We no longer apply `overflow: visible` to the renderTo target.

`Component.originToSVG()` renamed to `Component.originToRoot()`.

Added `Component.root()` and `Component.isRoot()` methods.

Added `Component.element()` which returns the root HTML Element for that given component.

The internal DOM hierarchy has changed; existing CSS selectors targetting Plottable elements may no longer work. The gist of the changes are:
1. `content/foreground/background/box-container` are now `<svg>`s instead of `<g>`s
2. Table and Group now place their children on the `.component` element instead of on the `.content`.

# Canvas Renderer

This release adds preliminary support for rendering Rectangle and Bar Plot's visual primitives (the `<rect>`s) onto a single Canvas element rather than many SVG elements. Canvas rendering should improve performance for Plots with many elements, and avoid crashing the browser due to an overloaded DOM.

Plots now expose a `plot.renderer("svg" | "canvas")` method to tell the Plot to render to SVG or to Canvas. Currently:

* Only rectangle plot and bar plot are supported, supporting the `stroke-width`, `stroke`, `fill`, and `opacity` attributes.
* No animations are supported
* All `PlotEntity` objects (from calling `entities()`, `entitiesAt()`, `entitiesIn()`, or `entityNearest()`) returned from plots using the canvas renderer will have a null `selection` property (so e.g. changing the color of a clicked bar in Canvas is not possible)

# API Changes

### Click Interaction

The `DoubleClick` interaction has been combined with `Click` and internally controls overlap between the two events.
- callbacks are registered with `onDoubleClick` and unregistered with `offDoubleClick`
- on a `dblclick` event, the single click callback will not be called

```js 
// old:

var singleClick = new Plottable.Interactions.Click();
var doubleClick = new Plottable.Interactions.DoubleClick();

singleClick.onClick(...) // will fire on both physical click instances
doubleClick.onDoubleClick(...)

// new:

var click = new Plottable.Interactions.Click();
click.onClick(...) // only fires on the first physical click
click.onDoubleClick(...) // only fires on the physical click corresponding to a double-click
```

### Dispatchers
`Dispatchers.Mouse.getDispatcher` and `Dispatchers.touch.getDispatcher` should now be passed Components instead of SVG elements.

`eventInsideSVG` renamed to `eventInside` and now must be passed the Component to test as the first argument.

### Considering removing `foreground()` and `background()`
We are considering removing the `Component.foreground()` and `Component.background()` from our public API since they're only used as a 3rd party hook just in case users would like to do further modification of the chart. Let us know your thoughts at #3260.

# Bugfixes

* Fix `Entity.position` sometimes not giving the pixel position. 
* Fix `nearestEntity` comparing entities in data space, which didn't make sense for categorical axes.

# Enhancements

* Performance of drawing labels has been improved across the board.

This is the second in a series of beta releases for the next major revision of Plottable, v3.0.0. Please read on for a list of changes in beta.2, or track the v3.0.0 milestone at https://github.com/palantir/plottable/milestone/64.

# d3 v4

We now use d3 v4.5.0, which opens the door to many bugfixes and general improvements. **You will need to upgrade your d3 dependency to point to 4.5.0 accordingly**:

Script tag:

``` html
<!-- old -->
<script src="//cdnjs.cloudflare.com/ajax/libs/d3/3.5.16/d3.js"></script>
<!-- new -->
<script src="//cdnjs.cloudflare.com/ajax/libs/d3/4.5.0/d3.js"></script>
```

requireJS:

``` js
require.config({
    paths: {
        // old
        d3: "https://cdnjs.cloudflare.com/ajax/libs/d3/3.5.16/d3",
        // new
        d3: "https://cdnjs.cloudflare.com/ajax/libs/d3/4.5.0/d3",
    },
});
```

If you use d3 elsewhere, that code will need to be upgraded to v4 semantics. See [Changes in D3 4.0](https://github.com/d3/d3/blob/master/CHANGES.md).

### Typescript users

If you depend on `@types/d3`, you will need to upgrade your codebase to use `@types/d3@4.5.0`.

# API Changes

The upgrade to d3v4 has also cause some API changes:

### LinePlot/AreaPlot

`.interpolator()` has been renamed to `.curve()`. `.interpolator()` used to take strings of the form `"linear-closed"`, coinciding with d3v3 easing names. These are now camelCased (`"linear-closed"` -> `"linearClosed"`). [Here's the full list](https://github.com/palantir/plottable/blob/f4586cd9a8f84b71dabdf284ccbbde73b26335b4/src/plots/linePlot.ts#L49) of accepted curve names. It also now accepts a d3.curveFactory:

``` js
linePlot.curve(d3.curveCatmullRom.alpha(0.5))
```

See [d3-shape#curves](https://github.com/d3/d3-shape#curves) for more info.

### EasingAnimator

`EasingAnimator.easingMode()` used to take strings of the form `"exp-in-out"`, coinciding with d3v3 easing names. These are now camelCased (`"exp-in-out"` -> `"expInOut"`). [Here's the full list](https://github.com/palantir/plottable/blob/f4586cd9a8f84b71dabdf284ccbbde73b26335b4/src/animators/easingAnimator.ts#L58) of accepted easing names. It also now accepts an arbitrary mapping function:

``` js
animator.easingMode((t) => Math.sin(t * Math.PI))
```

See [d3-ease](https://github.com/d3/d3-ease/blob/master/README.md#d3-ease) for more info.

### SymbolFactory
- `triangleUp()` renamed to `triangle()`.
- `triangleDown()` removed.
- Added `wye()` and `star()`.

# Dropping IE9 support

We are bumping our minimum supported version of Internet Explorer from 9 to 11. IE9 is no longer supported by Microsoft and users are recommended to upgrade to a newer browser. Future releases should not be expected to have IE9 compatibility. Please let us know your thoughts about this on #3243.


This is the first in a series of beta releases for the next major revision of Plottable, v3.0.0. Please read on for a list of changes in beta-1, or track the v3.0.0 milestone at https://github.com/palantir/plottable/milestone/64.

## Module Format

The codebase is now written in ES2015 Module format and we now publish our modules on npm. Users should be able to pull in just the parts of Plottable they care about using import statements:

``` js

// import just the Category Axis
import { Category } from "plottable/build/src/axes/categoryAxis";

```

Upon upgrading, Typescript consumers may see "cannot be named" errors like:

`Error:(16, 17) TS4058:Return type of exported function has or is using name 'Scale' from external module "<path>/plottable/build/src/scales/scale" but cannot be named.`

This occurs when your module exports a Plottable type. The recommended fix is to explicitly type the exported type:

``` ts
// bad
export const k = new Plottable.Plots.Bar();

// good
export const k: Plottable.Plots.Bar = new Plottable.Plots.Bar();
```

## npm changes

The npm package now simply contains our modules and typings. We've removed UMD support on npm (which didn't make much sense anyways). 

## standalone plottable.js

We are considering removing the standalone plottable.js file from our repository, which means directly referencing the file (e.g. through rawgithub.com) will no longer be supported. Please let us know your thoughts about this on #3212.

## bower

We are considering dropping bower support. Bower is an outdated package manager and removing support for it will simplify maintenance burden. Please let us know your thoughts about this on #3212.

## tickLabelShearAngle

Added `tickLabelShearAngle` property to `CategoryAxis` to enable shearing of long tick label text.

The existing `tickLabelRotationAngle` property can only rotate the text in the four cardinal directions, but `tickLabelShearAngle` can be any number of degrees from -80 to 80.

Note that while the lines of sheared text will still be wrapped within the bounds of the "primary" dimension (i.e. "width" in non-rotated text), the text may overflow the bounds of the "secondary" dimension (i.e. "height" in non-rotated text).

![image](https://cloud.githubusercontent.com/assets/569364/22897202/e80ad51c-f1f0-11e6-8fe5-13c9c9a52638.png)

## Improvements
- Pan/Zoomed Category Axes will only take up as much space as needed to show available ticks (also improves perf) #3223 
- Fix stacked bar labels for date axes (#3208)
- Reduce memory leaks in Plots.Bar.entityNearest and entitiesIntersecting (#3220)
- Drastically increase perf by NOT invalidating text measuring cache on every render. Added explicit method to invalidate if necessary. (#3230)
