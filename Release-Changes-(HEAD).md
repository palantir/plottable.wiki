## Features
### `entitiesAt()` on `Plots.Scatter`
* Users can now query for `Entities` that contain a given point on `Plots.Scatter` with `.entitiesAt()`

### Labels on `Plots.Rectangle`
* `Plots.Rectangle` now supports labels:

    ```Rectangle.label(label?: Accessor<string>)```: gets/sets label accessor

    ```Rectangle.labelsEnabled(enabled?: boolean)```: gets/sets label enabled status

## Bugfixes
* `Axes.Time` now properly includes uses its `margin()` ([#2042](https://github.com/palantir/plottable/issues/2042)).
* Visual improvement to `Plots.Pie` sector stroke ([#2492](https://github.com/palantir/plottable/issues/2492)).
* Negative values no longer rendered on `Plots.Pie` ([#2611](https://github.com/palantir/plottable/issues/24611)).