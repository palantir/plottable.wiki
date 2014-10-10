# 0.33.0

This release contains two major API changes. First, all Plots have been converted over to the `NewStylePlot` API that we unveiled in [version 0.25.0](https://github.com/palantir/plottable/releases/tag/v0.25.0) with `StackedBar` and `ClusteredBar` plots. This will significantly increase API consistency, and make it easier for us to develop new features in the future. Also, we have removed the `Plottable.Abstract` module, instead moving all abstract classes to the appropriate module for their functionality. Thus, for example, `Plottable.Abstract.Axis` was renamed to `Plottable.Axis.AbstractAxis`. This will only affect Typescript consumers, who should see more sensible autocomplete information, and contributors, who will find a better-organized module system. For help upgrading, check out the **Upgrade Instructions** section of these release notes.

Additionally, we have altered the `plottable.d.ts` typing file published so as to include the `_protected` methods and variables as well as publicly-exposed methods. This will make it easier for Typescript developers to modify Plottable's internals and change the functionality. Be cautious when modifying or depending on `_protected` methods, as they are not part of the publicly supported API and their behavior may change without warning in future versions. 

## Features
* Stacked Bars now animate as all rectangles in a single bar animating upward at the same time instead of how it was previously where each rectangle would animate and then stagger.

## Bugfixes


## API Breaks
### Conversion to `NewStylePlot` API:
`Plot.Scatter`, `Plot.Line`, `Plot.Area`, `Plot.Grid`, `Plot.HorizontalBar`, and `Plot.VerticalBar` were all converted to the `NewStylePlot` API. Thus, instead of taking a dataset in the constructor, datasets may now be added via the `Plot.addDataset` call. Here is a re-cap for how the new, consistent `Plot` API works.

**Adding datasets**
* `Plot.addDataset(key: string, dataArray: any[]): Plot` Add a data to the plot, registered with given key. The data is automatically converted into a `Plottable.Dataset`.
* `Plot.addDataset(key: string, dataset: Plottable.Dataset): Plot` Add a dataset to the plot, registered with given key. 
* `Plot.addDataset(dataArray: any[]): Plot` Add data to the plot. The data is automatically converted into a `Plottable.Dataset`.
* `Plot.addDataset(dataset: Plottable.Dataset): Plot`. Add a dataset to the plot.

**Removing datasets**
* `Plot.removeDataset(key: string): Plot` Remove a dataset from the plot by given key.
* `Plot.removeDataset(dataArray: any[]): Plot` Remove a dataset from the plot by reference equality with the underlying data.
* `Plot.removeDataset(dataset: Plottable.Dataset): Plot` Remove a dataset from the plot by direct reference.

**Retrieving datasets**
* `Plot.datasets(): Plottable.Dataset[]` return all datasets bound to the `Plot`.


## Typescript-only API Breaks
The `Plottable.Abstract` module was removed. Classes have been renamed as follows:
* `Plottable.Abstract.Scale`              -> `Plottable.Scale.AbstractScale`
* `Plottable.Abstract.QuantitativeScale`  -> `Plottable.Scale.AbstractQuantitative`
* `Plottable.Abstract.Component`          -> `Plottable.Component.AbstractComponent`
* `Plottable.Abstract.ComponentContainer` -> `Plottable.Component.AbstractComponentContainer`
* `Plottable.Abstract.Axis`               -> `Plottable.Axis.AbstractAxis`
* `Plottable.Abstract.Plot`               -> `Plottable.Plot.AbstractPlot`
* `Plottable.Abstract.XYPlot`             -> `Plottable.Plot.AbstractXYPlot`
* `Plottable.Abstract.BarPlot`            -> `Plottable.Plot.AbstractBarPlot`
* `Plottable.Abstract.Stacked`            -> `Plottable.Plot.AbstractStacked`
* `Plottable.Abstract.Drawer`             -> `Plottable.Drawer.AbstractDrawer`
* `Plottable.Abstract.Dispatcher`         -> `Plottable.Dispatcher.AbstractDispatcher`
* `Plottable.Abstract.Interaction`        -> `Plottable.Interaction.AbstractInteraction`

Since all `Plots` are now `NewStylePlots`, we have removed the redundant `NewStylePlot` class. `NewStyleBarPlot` was also removed.

We stopped prefixing interfaces with the letter `I`. Interfaces have been renamed as follows:
* `IAppliedAccessor` -> `AppliedAccessor`
* `IAttributeToProjector` -> `AttributeToProjector`
* `IBroadcasterCallback` -> `BroadcasterCallback`
* `IDataset` -> DatasetInterface
* `IExtent` -> `Extent`
* `IKeyEventListenerCallback` -> `KeyEventListenerCallback`
* `IListenable` -> `Listenable`
* `IMetadata` -> `Metadata`
* `IPlotAnimator` -> `PlotAnimator`
* `IPlotAnimatorMap` -> `PlotAnimatorMap`
* `IRenderPolicy` -> `RenderPolicy`
* `IWrappedText` -> `WrappedText`
* `_IAccessor` -> `Accessor`
* `_IProjector` -> `Projector`
* `_ISpaceRequest` -> `SpaceRequest`
* `_IPixelArea` -> `PixelArea`
* `_ITimeInterval` -> `TimeInterval`

Additionally, we fixed the typing information on some `Animator` return values, so that they now correctly return `D3.Transition.Transition` or `any` instead of `D3.Selection`. See https://github.com/palantir/plottable/pull/1104/ for more details.

## Upgrade Instructions
The typing breaks consist solely of renames and should be very easy to resolve. The actual API breaks will take a little more work to resolve but should still be very straightforward. Every use of a `Plot.Scatter`, `Plot.Line`, `Plot.Area`, `Plot.Grid`, `Plot.HorizontalBar`, or `Plot.VerticalBar` must be converted. 
* Their constructors have all changed; they no longer take data as the first argument. For example, the signature for `Plot.Scatter` has changed from `Plot.Scatter(data, xScale, yScale)` to `Plot.Scatter(xScale, yScale)`. 
* The `Plot.dataset` method no longer exists for setting or retrieving the dataset.
* `Plot.addDataset()` must be used to add data to the plot. 
Other than that, everything should be the same. If your plots do not render and you see `Error: XYPlots require an xScale and a yScale` printed to the console, then that means that for at least one of your plots you have forgotten to remove the first `dataset` argument. 

## Future planned API breaks
* We are planning to deprecate `Plot.HorizontalBar` and `Plot.VerticalBar` in favor of `Plot.Bar` where the constructor will allow you to set the orientation.
