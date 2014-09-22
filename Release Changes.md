# 0.30.0
### Features
* Pie plots have been implemented!  Pie plots are a common plot mainly to show the proportion a certain entity's value is from the total.
  * Primary projection attributes include inner-radius, outer-radius, fill, and value
Example usage:
```
public makeExamplePiePlot(svg) {
  var exampleData = [{name: "Alice", expenses: 20},
                     {name: "Bob", expenses: 30},
                     {name: "Carol", expenses: 50}];
  var piePlot = new PiePlot().addDataset(exampleData)
                             .project("value", "expenses")
                             .renderTo(svg);
}
```

### Bugfixes
* Text measurement no longer throws errors in Firefox when the chart is hidden with `display: none`.
* `Scale.Time` now properly coerces `null` values.

### API Breaks
* `scale.ticks(count)` no longer sets the default number of tick values to generate.
* `scale.numTicks(count)` has been added, and can be used to set the default number of tick values to generate.

#### Typescript-only API Breaks
