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

### `Formatter` in Legend
Previously, a Legend displays the domain values of its Color Scale. Now Plottable supports Legend.formatter(), which can be used to format the displayed text.  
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

## Bug Fixes
* Fix a bug where auto-domain does not work when attaching a Scale after rendering and auto-range the Scale of x and y on Plots.XYPlot ([#2396](https://github.com/palantir/plottable/issues/2396)).
* `clipPath` is now enabled on `SelectionBoxLayer` ([#2769](https://github.com/palantir/plottable/issues/2769)).
* `Scales.Time` now have a larger default domain ([#2740](https://github.com/palantir/plottable/issues/2740)).