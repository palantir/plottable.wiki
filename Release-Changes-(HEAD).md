## Features

## Bug Fixes
* Previously in a horizontal bar plot, the label is hidden when there's enough space to show it or partially cut off by the y axis. This has been fixed. [#2736](https://github.com/palantir/plottable/pull/2736)
* Horizontal bar plots now autodomain correctly. Previously if `plot.autoDomain()` was called after `plot.renderTo()`, the first and the last bar of the plot were cut off. Fixed in [#2735](https://github.com/palantir/plottable/pull/2735)
* Previously When there are several components in a group, the cursor style only show on the top component.This has been fixed. [#2749](https://github.com/palantir/plottable/pull/2749)



