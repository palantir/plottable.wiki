This API reference is still under construction. It may change at any time if the API changes.  
  
##Component  
**constructor**()  
  creates a new Component.  
  
**anchor**(element: D3.Selection)  
  Attaches the component to the specified element.  
  Usually only directly invoked on root-level elements.  
  @returns the calling component.  
  
**computeLayout**(xOffset?: number, yOffset?: number, availableWidth?: number, availableHeight?: number)  
  Computes the size, position, and alignment from the specified values.  
  If no parameters are supplied and the component is a root node,  
  they are inferred from the size of the component's element.  
  @returns the calling component.  
  
**render**()  
  Renders the component.  
  @returns the calling component.  
  
**registerInteraction**(interaction: Interaction)  
  Attaches *interaction* to the component, so that *interaction* listens for events on the component.  
  @returns nothing.  
  
**classed**(cssClass: string, addClass?: boolean)  
  If *addClass* is supplied, adds/removes the specified CSS class on the component, then  
    @returns the calling component.  
  Otherwise,  
    @returns whether or not the component has the specified CSS class.  
  
**rowWeight**(newVal?: number)  
  If *newVal* is supplied, sets the component's row weight to the specified value, then  
    @returns the calling component.  
  Otherwise,  
    @returns the current row weight.  
  
**colWeight**(newVal?: number)  
  If *newVal* is supplied, sets the component's column weight to the specified value, then  
    @returns the calling component.  
  Otherwise,  
    @returns the current column weight.  
  
**rowMinimum**(newVal?: number)  
  If *newVal* is supplied, sets the component's row minimum to the specified value, then  
    @returns the calling component.  
  Otherwise,  
    @returns the current row minimum.  
  
**colMinimum**(newVal?: number)  
  If *newVal* is supplied, sets the component's column minimum to the specified value, then  
    @returns the calling component.  
  Otherwise,  
    @returns the current column minimum.  
  
  
##Scale  
**constructor**(scale: D3.Scale.Scale)  
  Creates a new scale given a D3 Scale.  
  
**scale**(value: any)  
  @returns the range value corresponding to the supplied domain value.  
  
**domain**(values?: any[])  
  If *values* is supplied, sets the domain of the scale to the specified values, then  
    @returns the calling scale.  
  Otherwise,  
    @returns the current domain.  
  
**range**(values?: any[])  
  If *values* is supplied, sets the range of the scale to the specified values, then  
    @returns the calling scale.  
  Otherwise,  
    @returns the current range.  
  
**copy**()  
  @returns a new Scale that is a copy of the current scale, minus registered listeners.  
  
**registerListener**(callback: IBroadcasterCallback)  
  Registers a callback to be called when the scale's domain is changed.  
  @returns the calling Scale.  
  
##QuantitiveScale  
@extends Scale  
  
**constructor**(scale: D3.Scale.QuantitiveScale)  
  Creates a new QuantitiveScale given a D3 QuantitiveScale.  
  
**invert**(value: number)  
  @returns the domain value corresponding to the supplied range value.  
  
**ticks**(count: number)  
  @returns an array with the specified number of tick values spanning the scale's range.  
  
**widenDomain**(newDomain: number[])  
  Sets the domain to cover both the scale's current domain and the supplied newDomain.  
  @returns the calling QuantitiveScale.  
  
##LinearScale  
@exends QuantitiveScale  
  
**constructor**(scale?: D3.Scale.LinearScale)  
  Creates a new LinearScale given a D3 LinearScale.  
  If *scale* is not supplied, creates a LinearScale using the default values (range and domain set to [0, 1]).  
  
  
##Axis  
@extends Component  
  
**constructor**(scale: Scale, orientation: string, formatter: any)  
  Creates an Axis with the specified Scale, orientation, and d3 formatter.  
  *orientation* is one of left/right/top/bottom.  
  If *formatter* is not supplied, a default one is used.  
  
##XAxis  
@extends Axis  
  
##YAxis  
@extends Axis  
  
  
##Table  
@extends Component  
  
**constructor**(rows: Component[][], rowWeightVal?:number , colWeightVal?: number)  
  Creates a new Table with the given rows of components and the given row and column weight.  
  if *rowWeightVal* and *colWeightVal* are not supplied, they default to 1.  
  
**public padding**(rowPadding: number, colPadding: number)  
  Sets the internal padding above/below in each row (*rowPadding*) and the padding left/right in each column (*colPadding*).  
  @returns the calling table.  
  
  
##Label  
@extends Component  
  
**constructor**(text:string, orientation?: string)  
  Creates a new label with the specified text and orientation (One of horizontal/vertical-left/vertical-right).  
  If *orientation* is not specified, it defaults to horizontal.  
  
**setText**(text: string)  
  Sets the Label's text to *text*.  
  @returns the calling Label.  
  
  
##TitleLabel  
@extends Label  
  
  
##AxisLabel  
@extends Label  
  
  
##Renderer  
@extends Component  
  
**constructor**(dataset?: IDataset)  
  Creates a Renderer for the specified dataset.  
  The dataset can be changed later.  
  
**data**(dataset: IDataset)  
  Sets the renderer's dataset to the supplied dataset.  
  @returns the calling Renderer.  
  
  
##XYRenderer  
@extends Renderer  
  
**constructor**(dataset: IDataset, xScale: QuantitiveScale, yScale: QuantitiveScale, xAccessor?: IAccessor, yAccessor?: IAccessor)  
  Creates an XYRenderer for the specified dataset, using the specified *xScale* and *yScale*.  
  The XYRenderer is automatically registered as a listener for the specified scales, and will update when they update.  
  *xAccessor* and *yAccessor* are functions that extract x and y values from the dataset's data array.  
    If accessors are not supplied, default accessors are used.  
  
**invertXYSelectionArea**(pixelArea: SelectionArea)  
  Given a SelectionArea with pixel ranges,  
  @returns a SelectionArea with the scale ranges.  
  
**getSelectionFromArea**(area: SelectionArea)  
  Given a SelectionArea with scale ranges,  
  @returns a D3 selection of the data within the selected area.  
  
**getDataIndicesFromArea**(area: SelectionArea)  
  Given a SelectionArea with scale ranges,  
  @returns an array of the indices of the data within the selected area.  
  
  
##LineRenderer  
@extends XYRenderer  
  
**constructor**(dataset: IDataset, xScale: QuantitiveScale, yScale: QuantitiveScale, xAccessor?: IAccessor, yAccessor?: IAccessor)  
  Creates a LineRenderer for the specified dataset, using the specified xScale and yScale.  
  The LineRenderer is automatically registered as a listener for the specified scales, and will update when they update.  
  *xAccessor* and *yAccessor* are functions that extract x and y values from the dataset's data array.  
    If accessors are not supplied, default accessors are used.  
  
  
##CircleRenderer  
@extends XYRenderer  
  
**constructor**(dataset: IDataset, xScale: QuantitiveScale, yScale: QuantitiveScale, xAccessor?: IAccessor, yAccessor?: IAccessor, size: number)  
  Creates a CircleRenderer for the specified dataset, using the specified xScale and yScale.  
  The CircleRenderer is automatically registered as a listener for the specified scales, and will update when they update.  
  *xAccessor* and *yAccessor* are functions that extract x and y values from the dataset's data array.  
  *size* is the radius of the circles; it defaults to 3.  
    If accessors are not supplied, default accessors are used.  
  
  
##BarRenderer  
@extends XYRenderer  
**constructor**(dataset: IDataset,  
                xScale: QuantitiveScale,  
                yScale: QuantitiveScale,  
                xAccessor?: IAccessor,  
                x2Accessor?: IAccessor,  
                yAccessor?: IAccessor)  
  Creates a BarRenderer for the specified *dataset*, *xScale*, and *yScale*.  
  The BarRenderer is automatically registered as a listener for the specified scales, and will update when they update.  
  *xAccessor* and *x2Accessor* are functions that extract the start and end positions of each bar from the dataset's data array.  
  *yAccessor* is a function that extracts the height of each bar from the dataset's data array.  
    If accessors are not supplied, default accessors are used.  
