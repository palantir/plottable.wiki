# v0.53.0
## Features
### Improvements to `getClosestPlotData()`
We've simplified the API. It now accepts a query point only, and the notion of "closest" differs by plot type:

* **[Justin, is this true for Pie and Grid?]** Scatter, Pie, and Grid plots retain the Euclidean norm 

* Line and area charts implement an x-then-y strategy; points are first compared by x-value and, if multiple points have the same x-value, their y-value is used as a tiebreaker

* Bar charts implement a similar x-then-y strategy, with the addition that bars containing the query point are defined to be distance 0. For horizontal bar charts, the strategy is y-then-x.

This makes it easy to show plot data tooltips in a user-friendly way.

## Bugfixes
* Plottable stops reading colors from CSS when a maximum of 256 colors is reached ([#1834](https://github.com/palantir/plottable/issues/1834))

## API-Breaking Changes

* getClosestPlotData() no longer accepts the two (optional) parameters withinValue and datasetKeys.

## Typescript-only API-Breaking Changes

## Other notes

## Upgrade Instructions

### Release Song
