# v0.37.0

## Features
### Bar Selection
* `getBars()` has been added to Bar Plots. The function takes in x and y pixel values or extents (`{min: number, max: number}`) and returns a `D3.Selection` consisting of any bars under the point/line/area. Unlike `selectBar()`, the bars will not receive the `selected` class.
* `getAllBars()` has been added to Bar Plots.  When called, `getAllBars()` will return a `D3.Selection` that contains all the bars in that plot.

These two methods should make it easier to write `Interaction` callbacks.

### Plot Metadata
Accessors passed to the `project()` call on `Plot`s can now take up to four arguments:
```Typescript
(datum: any, index?: number, userMetadata?: any, plotMetadata?: Plot.PlotMetadata) => any;
```
The third argument, `userMetadata`, consists of metadata that has been added to a `Dataset` object; see the "Bugfixes" section for more details.
The fourth argument, `plotMetadata`, contains plot-specific information. Currently, it contains only `datasetKey`, the key associated with the `Dataset` being plotted. This feature can be used to differentiate datasets in a `Plot`:
```Javascript
var colorScale = new Plottable.Scale.Color("Category20b");
var dataset = new Plottable.Dataset(data);
var plot = new Plottable.Plot.Scatter(xScale, yScale)
      .addDataset(dataset)
      .project("fill", function (d, i, u, m) { return m.datasetKey; }, colorScale);
```
![screen shot 2014-11-17 at 4 51 25 pm](https://cloud.githubusercontent.com/assets/2611549/5080817/795a4c20-6e7a-11e4-8ccc-2142b08ecc78.png)

### Time Axis Intervals
We've been meaning for a while to provide more control over the ticks on the multi-tiered `Axis.Time`.

`axisConfigurations()` can be used to get or set the current configurations of the axis. Currently, a `TimeAxisConfiguration` consists of an array of `TimeAxisTierConfiguration`s, one for each tier of the Axis:
```Typescript
interface TimeAxisConfiguration {
  tierConfigurations: TimeAxisTierConfiguration[];
}
```
Currently, up to two tiers are supported. A `TimeAxisTierConfiguration` consists of an *interval* (a time unit), a *step* (the number of units), and a *formatter*:
```Typescript
interface TimeAxisTierConfiguration {
  interval: D3.Time.Interval;
  step: number;
  formatter: Formatter;
};
```
For example, the following `TimeAxisTierConfiguration`:
```Typescript
{interval: d3.time.hour, step: 3, formatter: Formatters.time("%I %p")}
```
will produce a tier with ticks every three hours, formatted as 12-hour time: 12 AM, 3AM, 6AM, etc.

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
