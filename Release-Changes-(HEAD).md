## Features
* Users can now query for `Entities` that contain a given point on `Plots.Scatter` with `.entitiesAt()`

* `Plots.Rectangle` now supports labels:

    ```Rectangle.label(label?: Accessor<string>)```: gets/sets label accessor

    ```Rectangle.labelsEnabled(enabled?: boolean)```: gets/sets label enabled status

## Bugfixes
* `Axes.Time` now properly includes its `margin()` into the space that it is given. [#2042](https://github.com/palantir/plottable/issues/2042)
* visual improvement of `pie` sector stroke [#2492](https://github.com/palantir/plottable/issues/2492)
* skips negative values in `pie` plot [#2611](https://github.com/palantir/plottable/issues/24611)