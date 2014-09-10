# 0.29.0
### Features


### Bugfixes

### API Breaks
* Interactions no longer take a `Component` in their constructor, and are no longer registered using `registerWithComponent()`. Instead, the binding is created using the `registerInteraction()` call on the `Component`:

```
var click = new Plottable.Interaction.Click();
component.registerInteraction(click);
```


#### Typescript-only API Breaks
