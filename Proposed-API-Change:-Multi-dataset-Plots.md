We are considering a change to our API wherein a plot can take multiple data series.

Context: Presently, each Plot has one and only one datasource, which is set in the constructor, and can be swapped or modified, as follows:

```
var dataArr = [{x: 0, y: 1}...]
var plot = new Plottable.Plot.Line(dataArr, xScale, yScale) 
// dataArr was silently wrapped in a Plottable.DataSource
var dataSource = new Plottable.DataSource(dataArr);
var plot = new Plottable.Plot.Line(dataSource, xScale, yScale) 
// same result as the plot above
plot.dataSource(newDataSource) // change the datasource
plot.dataSource().data(newData) // change the data in the existing source
```
(The reason we have a DataSource object (as opposed to just keeping the arrays around) is that this allows us to have one dataset back multiple plots or scales, and broadcast updates to them as appropriate when the data changes. By the way, never modify the data array underneath a datasource directly rather than going through the API.)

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

We posit that the way to resolve this is to modify the `Plot` contract so it can handle multiple dataSources, each of which represent their own series.
```
new Plot(series?) // plot constructor optionally takes first series (for backcompat & convenience)
plot.series() // return a {seriesKey: DataSource} mapping
plot.addSeries(series, key?) // add series to the plot. if key is not provided, default to incrementing integers
plot.removeSeries(key) // remove a series by its key. 
plot.project(attribute: string, accessor: (datum: any, index: number, seriesKey: string, metadata: any) => any, scale)
// (note plot.project provides seriesKey as an argument to the accessor)
plot.projectSeries(seriesKey, attribute, accessor, scale) 
// plot.projectSeries will apply this projection only to the given series 
```

Now the use case where we want to make multiple line plots, assign them colors, and hide existing ones/add new ones is considerably easier. 
```
var lines = new Plottable.Plot.Line()
var color = new Plottable.Scale.Color("category10");
lines.project("x", "date", dateScale).project("y", "stock_price", yScale);
var seriesKeyAccessor = (d, i, seriesKey, metadata) => seriesKey;
lines.project("stroke", seriesKeyAccessor, color);
lines.addSeries(goog_data, "goog").addSeries(aapl_data, "aapl").addSeries(msft_data, "msft");
// suppose based on user interaction we want to toggle microsoft to hidden and add intel
lines.removeSeries("msft");
lines.addSeries(intc_data, "intc"); 
```

In the future, we could consider adding series-specific projectors in case the different series have different data formats:
```
// then suppose we want to add us treasury bond prices, but it has a different data format and different scale
lines.addSeries(treasuries_data, "try").projectSeries("try", "y", "bond_price", yScale2);
```

Meanwhile, there is now a natural interface for creating stacked bar charts:
```
var barPlot = new Plottable.Plot.Bar()
  .addSeries(apples_data, "apples")
  .addSeries(oranges_data, "oranges")
  .addSeries(mangos_data, "mangos")
  .project("x", "country", countryScale)
  .project("y", "number_of_fruit", yScale)
  .stack(["apples, oranges, mangos"])
```