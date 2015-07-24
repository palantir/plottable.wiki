
## Typescript 1.5
Plottable has upgraded to use Typescript 1.5. The only major change is that Typescript 1.5 includes definitions for `TouchEvent`; consequently, Plottable no longer takes a dependency on **touch-events.d.ts**. If you are still on Typescript 1.4, you will have to add those definitions to your project.

## Features
### `Plots.Waterfall`
<img width="406" alt="screen shot 2015-07-24 at 12 37 58 pm" src="https://cloud.githubusercontent.com/assets/1440449/8883088/1002ab3c-3201-11e5-899a-8fb95a280201.png">

`Plots.Waterfall` has been added. This plot can be used how a total value changes as a result of gains or losses, and extends `Plots.Bar`. It has the following additional API points:


* `.connectorsEnabled()`/`.connectorsEnabled(enabled)` - gets/sets whether connector lines should be enabled or not.
* `.total()`/`.total(total)` - gets/sets the `Accessor` for whether each bar represents a total or not. Must return a boolean.

Try it out: http://jsfiddle.net/h91a5pnj/


### `Formatter` for labels on `Plots.Pie`
<img width="312" alt="screen shot 2015-07-23 at 7 31 42 pm" src="https://cloud.githubusercontent.com/assets/1440449/8866458/8502d08c-3171-11e5-87c6-6b3632d397ae.png">

The labels on `Plots.Pie` can now be formatted using a `Formatter`. To get or set the `Formatter`, use the following API point:

```Typescript
labelFormatter(): Formatter;
labelFormatter(formatter: Formatter): Plots.Pie;
```

Try it out: http://jsfiddle.net/xLhh903y/

## Bugfixes
* `autorangeMode()` now works correctly on `Plots.Line` and `Plots.Segment` ([#2472](https://github.com/palantir/plottable/pull/2472)).
* The function passed to `Legend`'s `symbol()` method is now passed the correct index for each entry ([#2106](https://github.com/palantir/plottable/issues/2106)).
* On `Plots.Pie`, labels are correctly updated when data changes and removed when `labelsEnabled()` is set to false ([#2483]https://github.com/palantir/plottable/issues/2483)).

## Deprecations

## Performance improvements

## New API points

## Thank you