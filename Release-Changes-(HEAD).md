## Bug Fixes

* `entityNearest()` would crash on `Scatter`, `Pie`, `Rectangle`, and `Segment` `Plots` when no entities were drawn. Now it will return `undefined`([#2945](https://github.com/palantir/plottable/pull/2945)).