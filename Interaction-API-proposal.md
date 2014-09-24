**[Associated discussion thread](https://github.com/palantir/plottable/issues/1095)**

Ideally, all `Interaction`s should have similar APIs for using them, and a given type `Interaction` should work with a variety of components. Example:

```Javascript
var h = new Plottable.Interaction.Hover();
h.onHover(someSortOfCallback);
``` 
after which
```Javascript
legend.registerInteraction(h);
```
,
```Javascript
barPlot.registerInteraction(h);
```
or
```Javascript
scatterPlot.registerInteraction(h);
```
should all automatically do the right thing (although you should not be able to attach the same `Interaction` to multiple `Component`s)