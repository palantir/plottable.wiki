* Examples of Addons:
  * Gridlines 
  * Tooltip
  * Plot Labels (ex. Bar Labels)
  * Error Bars
  * Crosshairs 

* Description of Addons as Plottable sees fit


UI enhancements that can be built to further assist in visualization of user-specified data on top of default Plottable components. The idea behind addons came about because too many control knobs were being added as a part of the default. Depending on specific situations, addons can be created and utilized, and this way, Plottable can remain as a simple, flexible and modular chart library. (enter some analogy here)

* Implementation. 

There will be a new repository for Addons as it is for Plottable website, where users can build and share their own Addons. They can either choose to merge them to our repository or reference their addon repositories.

* Plottable Endpoints
  * get closest selections/datum inside/to a box/position
  * get hitbox, foreground, background of component
  * draw stop (attrToProjector _ animator)?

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