## Bug Fixes

* `entityNearest()` would crash on `Scatter`, `Pie`, `Rectangle`, and `Segment` `Plots` when no entities were drawn. Now it will return `undefined`.