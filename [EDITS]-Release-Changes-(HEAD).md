Plottable now uses Typescript 1.5. If you are upgrading to Plottable v1.4.0 while still using Typescript 1.4, please carefully read the upgrade instructions here **add link**.

We're excited to introduce a new plot: `Plots.Waterfall`! We've also added features and pushed bug fixes to `Plots.Pie`, ensuring that labels work as intended and adding formatters.

## Typescript 1.5
Plottable has been upgraded to use Typescript 1.5. The only major change is that Typescript 1.5 includes definitions for `TouchEvent`; consequently, Plottable no longer has a dependency on **touch-events.d.ts**. If you are still on Typescript 1.4, you will have to add those definitions to your project.

## Features
### `Plots.Waterfall`
![image](https://cloud.githubusercontent.com/assets/1175041/8484060/34584806-20aa-11e5-857c-5d1512406e7b.png)

`Plots.Waterfall` has been added. This plot can be used to show how positive and negative deltas affect initial values, and extends `Plots.Bar`. Unlike `Plots.Bar`, horizontal orientation is not an option for `Plots.Waterfall`, and `.labelsEnabled()` has not been implemented yet.

In addition to the traditional `.x()` and `.y()` accessors for plots, the following API points have been added:


* `.connectorsEnabled()`/`.connectorsEnabled(enabled)` - gets/sets whether connector lines should be enabled or not.
* `.total()`/`.total(total)` - gets/sets the `Accessor` for whether each bar represents a total or not. The function given to this endpoint must return a boolean.



Try it out: http://jsfiddle.net/812dzznp/


### `Formatter` for labels on `Plots.Pie`
<img width="312" alt="screen shot 2015-07-23 at 7 31 42 pm" src="https://cloud.githubusercontent.com/assets/1440449/8866458/8502d08c-3171-11e5-87c6-6b3632d397ae.png">

The labels on `Plots.Pie` can now be formatted using a `Formatter`. The new API points are:

```Typescript
labelFormatter(): Formatter;
labelFormatter(formatter: Formatter): Plots.Pie;
```

Try it out: http://jsfiddle.net/xLhh903y/

## Bugfixes
* `autorangeMode()` now works correctly on `Plots.Line` and `Plots.Segment` ([#2472](https://github.com/palantir/plottable/pull/2472)).
* The function passed to `Legend`'s `symbol()` method now uses the correct indices http://jsfiddle.net/fx0ub7b4/ ([#2106](https://github.com/palantir/plottable/issues/2106)).
* On `Plots.Pie`, labels are correctly updated when data changes and removed when `labelsEnabled()` is set to false ([#2483]https://github.com/palantir/plottable/issues/2483)).
