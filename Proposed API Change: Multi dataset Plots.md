Proposal for "New Style Plots" with a better dataset API
============

Context
---
This document outlined a proposed API change to Plottable wherein Plots can manage multiple datasets instead of being restricted to just one.
As of 9/12/2014, this API change is presently underway. The `Plottable.NewStylePlot` class implements this API, and is used by `Plottable.Plot.StackedBar` and `Plottable.Plot.ClusteredBar`. However, old plots like `Plottable.Plot.Scatter` and `Plottable.Plot.Line` do not yet implement it. Conversion of all plots to the new API is actively underway.

Proposal (August 2014)
---

We are considering a change to our API wherein a plot can take multiple data series.

Context: Presently, each Plot has one and only one Dataset, which is set in the constructor, and can be swapped or modified, as follows:

```
var dataArr = [{x: 0, y: 1}...]
var plot = new Plottable.Plot.Line(dataArr, xScale, yScale) 
// dataArr was silently wrapped in a Plottable.Dataset
var dataset = new Plottable.Dataset(dataArr);
var plot = new Plottable.Plot.Line(dataset, xScale, yScale) 
// same result as the plot above
plot.dataset(newDataset) // change the datasource
plot.dataset().data(newData) // change the data in the existing source
```
_The reason we have a Dataset object (as opposed to just keeping the arrays around) is that this allows us to have one dataset back multiple plots or scales, and broadcast updates to them as appropriate when the data changes. By the way, never modify the data array underneath a dataset directly rather than going through the API._

The issue with this approach is that it's pretty common to want to create a visual effect that's backed by multiple distinct data series (e.g: multiple lines on a `LinePlot`, or stacked bars on a `BarPlot`), but there's no support for doing this with a single plot, so it becomes necessary to make multiple Plots and merge them together to get multi-dataseries effects. This breaks separation of concerns. Let's suppose you have a chart with two data series being plotted by LinePlots and you want to add a third. Here's what the code would look like.

```
var plot1 = new Plottable.Plot.Line(data1, xScale, yScale);
var plot2 = new Plottable.Plot.Line(data2, xScale, yScale);
var merged = plot1.merge(plot2);
```
then something happens so that we want to remove the 2nd plot and add in a third dataset (maybe someone clicked on an interactive legend)
```
plot2.remove()
var plot3 = new Plottable.Plot.Line(data3, xScale, yScale);
merged.merge(plot3)
```
This is pretty bad since we want to change a data/visual property, but to accomplish this we have to change the structural layout of the chart, which will cause `_computeLayout` to be called (perf hit), et cetera. It's also just messy and unintuitive. And, (particularly motivating) it will be a huge pain to setup stacked bars under the present architecture.

We posit that the way to resolve this is to modify the `Plot` contract so it can handle multiple datasets, each of which represent their own series.
```
new Plot(data?) // plot constructor optionally takes first series (for backcompat & convenience)
plot.addDataset(key, data) // add dataset to the plot. 
plot.addDataset(data) // if key is not provided, default to incrementing integers
plot.removeDataset(key) // remove a series by its key. 
plot.projectSeries(seriesKey, attribute, accessor, scale) 
// plot.projectSeries will apply this projection only to the given series 
```

Now the use case where we want to make multiple line plots, assign them colors, and hide existing ones/add new ones is considerably easier. 
```
var lines = new Plottable.Plot.Line()
var color = new Plottable.Scale.Color("category10");
lines.project("x", "date", dateScale).project("y", "stock_price", yScale);
var seriesKeyAccessor = (d, i, metadata) => metadata.seriesKey;
lines.project("stroke", seriesKeyAccessor, color);
lines.addSeries("goog", goog_data).addSeries("aapl", aapl_data).addSeries("msft", msft_data);
// suppose based on user interaction we want to toggle microsoft to hidden and add intel
lines.removeDataset("msft");
lines.addSeries("intc", intc_data); 
```

In the future, we could consider adding series-specific projectors in case the different series have different data formats:
```
// then suppose we want to add us treasury bond prices, but it has a different data format and different scale
lines.addDataset("try", treasuries_data).projectSeries("try", "y", "bond_price", yScale2);
```

Meanwhile, there is now a natural interface for creating stacked bar charts:
```
var stackedPlot = new Plottable.Plot.StackedBar(xScale, yScale)
  .addSeries("apples", apples_data, "apples")
  .addSeries("oranges", oranges_data, "oranges")
  .addSeries("mangos", mangos_data, "mangos")
  .project("x", "country", countryScale)
  .project("y", "number_of_fruit", yScale)
  .datasetOrder(["mangos, oranges, apples"]) // if you want a different stacking order than the default
```