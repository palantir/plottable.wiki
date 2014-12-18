Plottable was meant to be a wrapper around D3 that would allow for plotting without needing to deal with the grit of D3 (Selections, Pixel Placement, etc.).  As a result, there was a philosophy surrounding never wanting to expose pure D3 to the user so that they can focus on using Plottable with only Plottable semantics.

However, as time went on, we have found that this restricts the user if they wanted to interact with the plot using their knowledge of D3 (Custom handlers on interactions).  Also, for developers we have not exposed such high-convenience functions often (the only one that comes to mind is the highly-convenient getBars function on bar plots).

We want to steer in the direction of getBars so that creating interaction logic within the codebase and from the user perspective gets significantly easier.

Below is a list of API endpoints that we may want to expose.

* BarPlot
 * getAllBars - already exposed
 * getBars - already exposed
 * getBarsForDataset - This is hidden away in our codebase but not exposed.  Seems useful
 * getAllBarsForDataset - Essentially getAllBars pertaining to a specific dataset.
* AreaPlot
 * getAllAreas - Same semantics as getAllBars
 * getClosestPoint - Hidden away and not exposed.
 * getClosestPointForDataset
 * getAllPoints - We only expose a single HoverTarget but there may be use in having a target per data point?
 * getAllPointsForDataset - Same conditions as above
 * getAreas - Same semantics as getBars
 * getAreasForDataset
* LinePlot
 * getAllLines
 * getAllPoints - Same criterion as AreaPlot's getAllPoints
 * getAllPointsForDataset - Same as above
 * getClosestPoint - Same as AreaPlot
 * getClosestPointForDataset
 * getLines
 * getLinesForDataset
* ClusteredBarPlot
 * getClusters
* StackedBarPlot
 * getStacks
* StackedAreaPlot
 * getStacks
* PiePlot
 * getAllSectors
 * getPie
 * getSectors
* ScatterPlot
 * getAllPoints
 * getAllPointsForDataset
 * getPoints
 * getPointsForDataset
