This page will summarize all discussions about add-ons in `Plottable`. 
* Examples of add-ons:
  * Gridlines 
  * Tooltip
  * Plot Labels (ex. Bar Labels)
  * Error Bars
  * Crosshairs 

* What is an "add-on" in `Plottable`?

UI enhancements that can be built to further assist in visualization of user-specified data on top of default Plottable components. The idea behind addons came about because too many control knobs were being added as a part of the default. Depending on specific situations, addons can be created and utilized, and this way, Plottable can remain as a simple, flexible and modular chart library. (enter some analogy here)

* Implementation. 

We plan to create a new repository for add-ons as it is for `Plottable` website. This approach will show that add-ons are not part of core library and will make them more visible.
Each add-on will be in separated folder, but we don't expect really heavy ones to create separate repository. 
Exposing simple, consistent API for add-ons and some samples will encourage users to contribute to add-on repository their work.

* Plottable endpoints

To accomplish above statement `Plottable` will come up with some endpoints to quickly retrieve particular component's properties. Here is a list of proposed endpoints:
  * `hitbox`, `foreground`, `background` - gets three major layers related to component:
    * access to `foreground`, `background` will allow user easily choose the order of drawing
  * `getAttributeToProjector` - gets applied (with both metadata) attributeToProjector for each dataset
  * `getClosestSelection(position)` - retrieves `selection`, which is closest to given position:
    * each component will come up with default implementation, but user is free to write own algorithm
    * NOTE: this endpoint seems to be in wrong place, because add-on should implement that.

Those methods might be wrap to interface:

``` TypeScript
export interface AddonAble {
 ...
}
```

This will help spotting meaningful methods for add-ons developers.

5. Live example

``` Javascript
var a = new AwesomeAddOn(component)
...
a.draw(svg)

a.draw = function() {
var v = component.getBackground();
v.drawSomething();
}
```