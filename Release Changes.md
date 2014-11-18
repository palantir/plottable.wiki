# v0.37.0

## Features
* 'selectBar()' has been renamed and reimagined into 'getBars()'.  'getBars()' will return the same bar as the one returned by the original 'selectBar()', however the selected class will not be applied/disapplied.
* `getAllBars()` has been implemented for AbstractBarPlots.  When called, `getAllBars()` will return a `D3.Selection` that contains all the bars in that particular plot.  This may be useful when one wants to affect all the bars at once through an interaction.
* Introduce plot metadata, which makes easier application different color per dataset in plot:
![screen shot 2014-11-17 at 4 51 25 pm](https://cloud.githubusercontent.com/assets/2611549/5080817/795a4c20-6e7a-11e4-8ccc-2142b08ecc78.png)

Can be achieved in few lines of code:
```
var colorScale = new Plottable.Scale.Color("Category20b");
var dataset = new Plottable.Dataset(data);
var plot = new Plottable.Plot.Scatter(xScale, yScale)
      .addDataset(dataset)
      .project("fill", function (d, i, u, m) { return m.datasetKey; }, colorScale);
```
* Expose API endpoint to customize Time Axis intervals.
     * Time Axis interval configuration is defined by `Axis.TimeAxisConfiguration`.
     * Each axis configuration supports up to two `Axis.TimeAxisTierConfiguration `.
     * Tier configuration says how axis should generate ticks and how format corresponding labels.
     * User provides array of available `Axis.TimeAxisConfiguration` and axis will iterate through that collection and will try to find first configuration, which tier configurations' fits allocated width for single label.
     * Due to performance axis does not check every generated labels if it fits. This might cause hiding particular labels and corresponding marks.
     * To better understand how ticks are generated please refer to [D3 Time Scales](https://github.com/mbostock/d3/wiki/Time-Scales#ticks)

## Bugfixes
* dataset metadata is passed correctly, so color scenario can be achieved by:
![screen shot 2014-11-17 at 5 00 58 pm](https://cloud.githubusercontent.com/assets/2611549/5080917/14a97dc6-6e7c-11e4-9d7c-dab12314e9da.png)
```
var dataset = new Plottable.Dataset(data, { color: red } );
var plot = new Plottable.Plot.Scatter(xScale, yScale)
      .addDataset(dataset)
      .project("fill", function (d, i, u, m) { return u.color; });
```

## API Breaks
* BarHoverInteraction has been removed, as per the warning in v0.34.0's release notes.
* `Formatters.time()` -> `Formatters.multiTime()`
* 'selectBar()' has been removed from AbstractBarPlot and has been restructured into 'getBars()'.

### Typescript API Breaks

## Other notes

## Upgrade Instructions
If you were using BarHoverInteraction, you should instead attach a HoverInteraction onto an AbstractBarPlot like so:
```
var hoverInteraction = new Plottable.Interaction.Hover();
barPlot.registerInteraction(hoverInteraction);
hoverInteraction.onHoverOver(hoverOverCallback);
hoverInteraction.onHoverOut(hoverOutCallback);
```
* The old 'selectBar()' behavior can be replicated by using the new 'getBars()' API and then applying the selected class as appropriate like so:
```
var barToSelect = barPlot.getBar(args);
barToSelect.classed("selected", true/false);
```

## Future Changes
