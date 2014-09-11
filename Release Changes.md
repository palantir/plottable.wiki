# 0.29.0
### Features


### Bugfixes

### API Breaks
* Interactions no longer take a `Component` in their constructor, and are no longer registered using `registerWithComponent()`. Instead, the binding is created using the `registerInteraction()` call on the `Component`:

```
var click = new Plottable.Interaction.Click();
component.registerInteraction(click);
```
* `Interaction.Click` now passes its callback a `Point` object instead of separate `x` and `y` values:
```
var cb = function(p) { console.log(p.x, p.y); };
click.callback(cb);
```
* The StandardChart API endpoint has been removed in lieu of a new project Chartographer, which is specifically designed to create easy charts backed by Plottable logic.
https://github.com/palantir/chartographer


#### Typescript-only API Breaks
