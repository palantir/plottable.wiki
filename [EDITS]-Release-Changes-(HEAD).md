## Overview
Plottable now uses Typescript 1.5! Depending on your version of Typescript you may need to add or delete `touch-events.d.ts` from your project. Please review the [upgrade instructions](https://github.com/palantir/plottable/wiki/Using-Plottable-With-Typescript-1.5).

We're excited to introduce a new plot: `Plots.Waterfall`. New features and bug fixes have been added to `Plots.Pie`. These changes ensure that labels work as intended and give you the ability to format labels.

## Typescript 1.5
Plottable has been upgraded to use Typescript 1.5. The only major change affecting Plottable users at this time is that Typescript 1.5 includes definitions for `TouchEvent`; consequently, Plottable no longer has a dependency on **touch-events.d.ts**. 

![screen shot 2015-07-24 at 3 52 55 pm](https://cloud.githubusercontent.com/assets/7527733/8886233/17d8f4fe-321c-11e5-9140-eab861d9c7d4.png): Depending on your current version of Typescript, you may need to add or remove `touch-events.d.ts`. Instructions are [here](https://github.com/palantir/plottable/wiki/Using-Plottable-With-Typescript-1.5).

## Features
### `Plots.Waterfall`
<img width="406" alt="screen shot 2015-07-24 at 12 37 58 pm" src="https://cloud.githubusercontent.com/assets/1440449/8883088/1002ab3c-3201-11e5-899a-8fb95a280201.png">

`Plots.Waterfall` has been added as an extension of `Plots.Bar`. This plot can be used to show how positive and negative deltas affect initial values. 

Note that horizontal orientation is not an option for `Plots.Waterfall`, and `.labelsEnabled()` has not been implemented yet.

In addition to the traditional `.x()` and `.y()` accessors for plots, the following API points have been added:

* `.total()`/`.total(total)` - gets/sets an `Accessor` which will return true for each data point representing a total, and false for data points representing deltas. The function given to this endpoint must return a boolean.
* `.connectorsEnabled()`/`.connectorsEnabled(enabled)` - gets/sets whether connector lines, indicated below, should be shown.

<img width="306" alt="screen shot 2015-07-24 at 4 24 10 pm" src="https://cloud.githubusercontent.com/assets/7527733/8886511/72f78cac-3220-11e5-8859-5b23d1e874ee.png">


Try it out: http://jsfiddle.net/h91a5pnj/


### `Formatter` for labels on `Plots.Pie`
<img width="312" alt="screen shot 2015-07-23 at 7 31 42 pm" src="https://cloud.githubusercontent.com/assets/1440449/8866458/8502d08c-3171-11e5-87c6-6b3632d397ae.png">

The labels on `Plots.Pie` can now be formatted using a `Formatter`. The new API points on `Plots.Pie` are:

```Typescript
labelFormatter(): Formatter;
labelFormatter(formatter: Formatter): Plots.Pie;
```

Try it out: http://jsfiddle.net/xLhh903y/

## Bugfixes
* `autorangeMode()` now works correctly on `Plots.Line` and `Plots.Segment`. Previously, using autorangeMode() would have resulted in larger domains than expected. Now there will be a tight domain around the data on the plot.  ([#2472](https://github.com/palantir/plottable/pull/2472)).
* The function passed to `Legend`'s `symbol()` method now uses the correct indices. This allows you to use the index of a legend entry to change the shape of its icon. ([#2106](https://github.com/palantir/plottable/issues/2106)).
* On `Plots.Pie`, labels will update when data changes. They are also removed when `labelsEnabled()` is set to false ([#2483] (https://github.com/palantir/plottable/issues/2483)).

