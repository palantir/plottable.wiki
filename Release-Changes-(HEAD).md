We're very excited to release off-bar labels this week! Previously `Plots.Bar` would only show labels if the labels would fit in the bars, which means very short bars didn't get any labels. Now, if labels do not fit inside a bar, they will be placed just outside of the bar. We're also releasing legend formatters, which gives developers the ability to alter the text of legend entries.

In this release we've also fixed two bugs on `Scales`, and added a clipPath to `SelectionBoxLayer`s.

## Features
### Better label display on `Plots.Bar`
<img width="410" alt="screen shot 2015-09-24 at 11 51 24 am" src="https://cloud.githubusercontent.com/assets/1440449/10083272/9e1c4522-62b2-11e5-86ee-fb4948938863.png">

When labels are enabled, `Plots.Bar` will now show labels off the bar if the label would not fit on the bar. The off-bar labels can be styled using the CSS class `off-bar-label`. On-bar labels carry the CSS class `on-bar-label`.

This feature also works on `Plots.ClusteredBar`, but has not yet been implemented on `Plots.StackedBar` ([#2795](https://github.com/palantir/plottable/issues/2795)).

Special thanks to **[@okal](https://github.com/okal)** for work on this feature. 

Try it out: http://jsfiddle.net/9qq0zw9u/

### Typescript 1.6
Plottable is now being developed using Typescript 1.6 (http://blogs.msdn.com/b/typescript/archive/2015/09/16/announcing-typescript-1-6.aspx), which includes features such as
* Class expressions
* User defined type guards
* Abstract classes
* Generic type aliases

To use the latest typescript features, please pull the latest release of Plottable and run `npm install`

### `Formatter` for Legend
![screen shot 2015-09-25 at 12 31 39 pm](https://cloud.githubusercontent.com/assets/7527733/10110353/88b81326-6381-11e5-9b8a-abcae143b033.png)

Previously, `Legend` entries displayed the domain values of the `Legend`'s `Scales.Color`. Now `Legend`s have the endpoint `.formatter()`, which can be used to format the displayed text.  If the legend uses a `comparator` function, it will be applied after the entries have been formatted.


``` typescript
/**
* Gets the Formatter for the text. 
*/
formatter(): Formatter;
/**
* Sets the Formatter for the text.
*
* @param {Formatter} formatter
* @returns {Legend} The calling Legend.
*/
formatter(formatter: Formatter): Legend;
```
Try it out: http://jsfiddle.net/cmf3ut7g/13/


## Bug Fixes
* Plottable had a bug where autodomain did not work when `Scales` was attached after rendering. `Scales` now autodomain correctly. ([#2396](https://github.com/palantir/plottable/issues/2396)).
* `clipPath`s are now enabled on `SelectionBoxLayer`. Previously, `SelctionBoxLayers` could be drawn outside of their table cell or svg. ([#2769](https://github.com/palantir/plottable/issues/2769)).
* `Scales.Time` now have a larger default domain, and will render with meaningful labels by default. ([#2740](https://github.com/palantir/plottable/issues/2740)).