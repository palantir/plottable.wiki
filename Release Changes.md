# 0.33.0

This release contains two major API changes. First, all Plots have been converted over to the `NewStylePlot` API that we unveiled in [version 0.25.0](https://github.com/palantir/plottable/releases/tag/v0.25.0) with `StackedBar` and `ClusteredBar` plots. This will significantly increase API consistency, and make it easier for us to develop new features in the future. Also, we have removed the `Plottable.Abstract` module, instead moving all abstract classes to the appropriate module for their functionality. Thus, for example, `Plottable.Abstract.Axis` was renamed to `Plottable.Axis.AbstractAxis`. This will only affect Typescript consumers, who should see more sensible autocomplete information, and contributors, who will find a better-organized module system. For full details on the API breaks, as well as advice on how to upgrade, see the API Breaks section of the release notes. 

### Features
* Stacked Bars now animate as all rectangles in a single bar animating upward at the same time instead of how it was previously where each rectangle would animate and then stagger.

### Bugfixes


### API Breaks
# Conversion to `NewStylePlot` API:
`Plot.Scatter`, `Plot.Line`, `Plot.Area`, `Plot.Grid`, `Plot.HorizontalBar`, and `Plot.VerticalBar` were all converted to the `NewStylePlot` API. Thus, instead of taking a dataset in the constructor, datasets may now be added via the `Plot.addDataset` call. Here is a re-cap for how the new, consistent `Plot` API works.

* `Plot.addDataset(key: string, dataArray: any[]): Plot` Add a data to the plot, registered with given key. The data is automatically converted into a `Plottable.Dataset`.
* `Plot.addDataset(key: string, dataset: Plottable.Dataset): Plot` Add a dataset to the plot, registered with given key. 
* `Plot.addDataset(dataArray: any[]): Plot` Add data to the plot. The data is automatically converted into a `Plottable.Dataset`.
* `Plot.addDataset(dataset: Plottable.Dataset): Plot`. Add a dataset to the plot.

There is a symmetrical API for removing datasets:

* `Plot.removeDataset(key: string): Plot` Remove a dataset from the plot by given key.
* `Plot.removeDataset(dataArray: any[]): Plot` Remove a dataset from the plot by reference equality with the underlying data.
* `Plot.removeDataset(dataset: Plottable.Dataset): Plot` Remove a dataset from the plot by direct reference.

`Datasets` can be retrieved from the `Plot`:
* `Plot.datasets(): Plottable.Dataset[]` return all datasets bound to the `Plot`.


#### Typescript-only API Breaks
