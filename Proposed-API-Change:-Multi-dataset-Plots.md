We are considering a change to our API wherein a plot can take multiple data series.

Context: Presently, each Plot has one and only one datasource, which is set in the constructor, and can be swapped or modified, as follows:

```
var dataArr = [{x: 0, y: 1}...]
var plot = new Plottable.Plot.Line(dataArr, xScale, yScale) // dataArr is silently wrapped in a Plottable.DataSource
var dataSource = new Plottable.DataSource(dataArr);
var plot = new Plottable.Plot.Line(dataSource, xScale, yScale) // same as above
plot.dataSource(newDataSource) // change the datasource
plot.dataSource().data(newData) // change the data in the existing source
```
_The reason we have a DataSource object (as opposed to just keeping the arrays around) is that this allows us to have one dataset back multiple plots or scales, and broadcast updates to them as appropriate when the data changes. By the way, never modify the data array underneath a datasource directly rather than going through the API._

The issue with this approach is that it's pretty common to want to create a visual effect that's backed by multiple distinct data series (e.g: multiple lines on a `LinePlot`, or stacked bars on a `BarPlot`), but there's no support for doing this with a single plot, so it becomes necessary to make multiple Plots and merge them together to get multi-dataseries effects. This breaks separation of concerns. Let's suppose you have a chart with two data series being plotted by LinePlots and you want to add a third. Here's what the code would look like, omitting lots of irrelevant (for our discussion) pieces like setting up scales et cetera.

```
var legend = new Plottable.Component.Legend(colorScale);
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

```
Plot.addSeries(seriesKey: string, series: array | Plottable.DataSource)
Plot.removeSeries(seriesKey: string)
Plot.series() // returns a 
Plot.project(attribute, accessor: (datum, index, seriesName, metadata), scale)
Plot.projectOnSeries(seriesKey, attribute, accessor, scale)
```