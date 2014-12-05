hello my name is Terence and I will become plottable addons

1. Examples of Addons:

Gridlines
Tooltip
Plot Labels (ex. Bar Labels)
Error Bars
Crosshairs 

2. Description of Addons as Plottable sees fit

3. Implementation. (ex. new repro called addons? folder? reference to other people's addons)

4. Plottable Endpoints
- get closest selections/datum inside/to a box/position
- get hitbox, foreground, background of component
- draw stop (attrToProjector _ animator)?

5. Live example


var a = new AwesomeAddOn(component)
...
a.draw(svg)

a.draw = function() {
var v = component.getBackground();
v.drawSomething();
}