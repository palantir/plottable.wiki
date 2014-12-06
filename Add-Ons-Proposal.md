* Examples of Addons:
  * Gridlines 
  * Tooltip
  * Plot Labels (ex. Bar Labels)
  * Error Bars
  * Crosshairs 

* Description of Addons as Plottable sees fit
UI enhancements that can be built to further assist in visualization of user-specified data on top of default Plottable components. 

* Implementation. (ex. new repro called addons? folder? reference to other people's addons)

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