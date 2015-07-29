## Features

## Performance improvements
### 30% speedup: `Axes.Numeric` rendering with approximated text size
An API point has been added to approximate text measurement on `Axes.Numeric`. When enabled with `usesTextWidthApproximation(true)`, this feature causes `Axes.Numeric` to render slightly faster by assuming all number characters are the same width. This feature is particularly useful in cases where you need to load many charts on one page.

`usesTextWidthApproximation()` defaults to **`false`**.

Try it out: http://jsfiddle.net/330wrfx1/

## Bugfixes
* Labels on `Plots.Bar` and `Plots.Pie` that would be cut off are instead hidden (#1728).

## Deprecations

## New API points