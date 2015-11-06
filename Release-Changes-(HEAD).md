## Bug Fixes

* `entityNearest()` would crash on `Scatter`, `Pie`, `Rectangle`, and `Segment` `Plots` if called when no entities were drawn. Now it will return `undefined`.