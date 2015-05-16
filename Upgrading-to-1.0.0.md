#Module Renames
The following modules have been renamed:
* `Component` -> `Components`
* `Plot` -> `Plots`
* `Drawer` -> `Drawers`
* `Scale` -> `Scales`
* `Animator` -> `Animators`
* `Axis` -> `Axes`
* `Dispatcher` -> `Dispatchers`
* `Interaction` -> `Interactions`
* `_Util` -> `Utils`

#Abstract Class Renames
Abstract classes have been renamed as follows:
* `Plottable.Components.AbstractComponent` -> `Plottable.Component`
* `Plottable.Plots.AbstractPlot` -> `Plottable.Plot`
* `Plottable.Plots.AbstractXYPlot` -> `Plottable.XYPlot`
* `Plottable.Drawers.AbstractDrawer` -> `Plottable.Drawer`
* `Plottable.Scales.AbstractScale` -> `Plottable.Scale`
* `Plottable.Scales.AbstractQuantitative` -> `Plottable.QuantitativeScale`
* `Plottable.Components.AbstractComponentContainer` -> `Plottable.ComponentContainer`
* `Plottable.Dispatchers.AbstractDispatcher` -> `Plottable.Dispatcher`
* `Plottable.Interactions.AbstractInteraction` -> `Plottable.Interaction`

#Removal of `project()`
`project()` previously performed a lot of magic in the background. For example, calling `.project("fill", () => "red")`, would set the `"fill"` attribute in the DOM to `"red"`, but calling `.project("x", ...)` set a variety of DOM attributes depending on what kind of `Plot` was used.
Furthermore, if the second argument to `project()` was a `string`, it would automatically be used as a key into the data (unless the string began with "#"...), meaning that `.project("fill", "red")` didn't do what might be expected.

We have decided to remedy this by splitting the functionality of `project()` into different functions.
##`attr()`
`attr()` previously existed as an alias for `project()`. Now, it directly sets DOM attributes to the results of an `Accessor` and a `Scale`:
```Typescript
attr(attr: string, attrValue: number | string | Accessor<number> | Accessor<string>): Plot;
attr<A>(attr: string, attrValue: A | Accessor<A>, scale: Scale<A, number | string>): Plot;
```
Example invocations:
* `plot.attr("stroke-width", 2);`
* `plot.attr("fill", "pink");`
* `plot.attr("fill", function(d) { return d.value >= 0 ? "green" : "red"; });`
* `plot.attr("stroke", function(d) { return d.type; }, colorScale);`

The `Scale` *must be passed as the third argument* for it to `autoDomain()` over the data passing through it.

`attr()` can also be invoked at as a getter that returns the `Accessor`-`Scale` binding for a particular attribute:
interface AccessorScaleBinding {
  accessor: Accessor;
  scale?: Scale;
}

##`x()`, `y()`, and other property setters
There are now methods for setting `Plot` properties that are not actual DOM attributes. These have a similar signature to `attr()`, taking in an `Accessor` and a `Scale`. For example:
```Typescript
x(x: number | Accessor<number>): XYPlot<X, Y>;
x(x: X | Accessor<X>, xScale: Scale<X, number>): XYPlot<X, Y>;
```
`x()` is used to set the "x" property on an `XYPlot`: the previous invocation would have been something like `project("x", function(d) { return d.x; }, xScale)`. Now, instead:
```Typescript
plot.x(function(d) { return d.x; }, xScale);
```
Here is the list of property setters:
* All `XYPlot`s: `x()` and `y()`
* `Plots.Area`: `y0`
* `Plots.Grid`: `x2()` and `y2()`
* `Plots.Pie`: `innerRadius()`, `outerRadius()`, and `sectorValue()`
* `Plots.Scatter`: `size()` and `symbol()`

## Upgrading
The conversion process to the new API is as follows:
### Step 0: `project()` --> `attr()`
Rename all invocations of `project()` to `attr()`. With a global find-replace:

- **FIND**: `project(`
+ **REPLACE**: `attr(`

### Step 1: Unpack all key-strings into `Accessor`s.
Previously, a `string` passed in as the second argument to `project()` would be used as a key into the data (unless it began with "#"), so `project("fill", "color")` was the same as `project("fill", function(d) { return d.color; })`. This functionality has been removed.

With a global find-replace (with regular expressions):
- **FIND**: `\.attr\("([^"]+)",\s*("[^"]+")`
+ **REPLACE**: `.attr("$1", function(d) { return d[$2]; }`

### Step 2: Converting `XYPlot` `project()` calls to property-setter calls
`project()` calls that did not directly set DOM attributes have been spun off into their own methods:
* `project("x", ...)` --> `x(...)`
* `project("y", ...)` --> `y(...)`
* `project("y0", ...)` --> `y0(...)`
* `project("size", ...)` --> `size(...)`
* `project("symbol", ...)` --> `symbol(...)`
* `project("x2", ...)` --> `x2(...)`
* `project("y2", ...)` --> `y2(...)`

With a global find-replace (with regular expressions):
- **FIND**: `\.attr\("(x|y|y0|size|symbol|x1|y1|x2|y2)",\s*`
+ **REPLACE**: `.$1(`

### Step 3: Converting `Plots.Pie` `project()` calls to property-setter calls
* `project("inner-radius", ...)` --> `innerRadius(...)`
* `project("outer-radius", ...)` --> `outerRadius(...)`
* `project("value", ...)` --> `sectorValue(...)`

With a global find-replace (with regular expressions):
- **FIND**: `\.attr\("(inner|outer)-radius",\s*`
+ **REPLACE**: `.$1Radius(`
- **FIND**: `\.attr\("value",\s*`
+ **REPLACE**: `.sectorValue(`


# Layout changes
## Adding `Component`s to `Group` and `Table`
The semantics of adding `Component`s to `Group`s and `Table`s has been improved. To add a `Component to a `Group`:
```Typescript
group.append(component);
```
This method was previously named `addComponent()` and took a `boolean` flag to signify which end of the `Group` to add to.

To add a `Component` to a `Table`:
```Typescript
table.add(component, rowIndex, columnIndex);
```
This method was previously `addComponent(rowIndex, columnIndex, component)`. To convert:
- **FIND**: `addComponent\((\d+),\s*(\d+),\s*([^)]+)\)`
+ **REPLACE**: `add($3, $1, $2)`

## `above()` and `below()` removed
These methods had some odd behavior -- combining two non-`Group` `Component`s would create a `Group` out of nowhere, but if the caller or target was a `Group` the non-`Group` `Component` would be added to the existing `Group`. If both caller and target were `Group`s one would be appended to the other, but it wasn't clear which way that would be.

Consequently, we have removed these API points. A `Group` must be explicitly created to group multiple `Component`s.

## No automagic `Group`s in `Table`s.
Continuing with the theme of not creating `Group`s automatically, adding a `Component` to an occupied cell in a `Table` will now throw an error.

# Registering for events
Previously, registering a callback would have been done like this:
```Typescript
clickInteraction.onClick(callback);
```
and removing it like this:
```Typescript
clickInteraction.onClick(null);
```
Now, to remove a callback:
```Typescript
clickInteraction.offClick(callback); // === operator used to decide which callback to remove
```

This change means that all `Interactions` now support multiple callbacks.

# Bugfixes
If you were previously using a `Scales.Color` inside an `Accessor`:
```Typescript
plot.project("fill", function(d) { return colorScale.scale(d.type); });
```
The `Scale`'s domain would have expanded to cover all the data, which was an error. `Scale`s must be passed as the third argument to `attr()` (or the second argument to the property setters) for the `Scale` to `autoDomain()` over all the data. Instead, do this:
```Typescript
plot.attr("fill", function(d) { return d.type; }, colorScale);
```