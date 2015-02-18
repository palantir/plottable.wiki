# v0.45.0

## Features
* `Plot.getAllSelections` now take in a string or an array of strings as arguments to the API endpoint.  The input should be the dataset key(s) that allow the plot to retrieve the selections associated with that dataset.  If no input is given, then all selections will be retrieved as per previous behavior.  If a single string is given, then only that dataset will be retrieved.  If an array is given, all specified datasets will be retrieved.  Invalid dataset keys are ignored.
* `areaPlot.getAllSelections` now retrieves the line path elements on an areaPlot as well as the area path elements.

## Bugfixes

* When `Axis.Category` does its space calculation, it used to report that it would only want more space if the labels did fit and would not want more space if labels did not fit...  This has been corrected such that when labels that do not fit, `Axis.Category` will try to get more space.

## API-Breaking Changes

* `ResizeBroadcaster` has been removed, and the `refresh` function has been renamed `redraw` in `abstractComponent.ts`. We find that the user often has a better sense of when to redraw, and with an exposed API point for redraws, users should be able to write this implementation themselves. For example, the following is a way to replicate the original ResizeBroadcaster behavior on a pie chart that occupies the entire screen:

```
var plot = new Plottable.Plot.Pie().addDataset(data).project("value", "value").renderTo(svg);
window.addEventListener('resize', function(event) {
    plot.redraw();
});
```

* `Broadcaster` now passes correctly arguments to its callbacks one at a time, rather than as an array of `any[]`s ([#1583](https://github.com/palantir/plottable/issues/1583)).


### Typescript API Breaks

## Other notes

## Upgrade Instructions

## Future Changes

### Release Song
