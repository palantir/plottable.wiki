## Features

## Bug Fixes
* Previously on horizontal `Plots.Bar`, the labels would sometimes be hidden when there was enough space to show them, or show when partially cut off. This has been fixed ([#2736](https://github.com/palantir/plottable/pull/2736)).
* Horizontal `Plots.Bar` now autodomain correctly. Previously if `plot.autoDomain()` was called after `plot.renderTo()`, the first and the last bar of the plot were cut off ([#2704](https://github.com/palantir/plottable/issues/2704)).
* Custom cursors now show on all `Component`s in a `Group` ([#2749](https://github.com/palantir/plottable/pull/2749)).



