This document is intended to catalog tricks in Plottable that will improve performance. 

* `Axes.Numeric.usesTextWidthApproximation(true)` will speed up Axis rendering. [Details](https://github.com/palantir/plottable/releases/tag/v1.5.0)
* `plot.deferredRendering(true)` will speed up plot rendering with PanZoomInteractions. [Details](https://github.com/palantir/plottable/releases/tag/v1.2.0)