

## Features

### Miscellaneous 
* AutoDomain-ing on a bar plot with wide bars now extends the domain to account for the width of the bar, instead of shrinking the bar

## Bugfixes
* Formatters given a non-integer precision now throw an error instead of having weird silent behavior ([#2527](https://github.com/palantir/plottable/issues/2527)).
* When PanZooming a bar plot, the bars no longer shrink / flicker when the first and last bar cross the edges ([#2545](https://github.com/palantir/plottable/issues/2545)).
* `DragBoxLayer` will no longer show move/resize cursors if it is not `enabled()` ([#2542](https://github.com/palantir/plottable/issues/2542)).