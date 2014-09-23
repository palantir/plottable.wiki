Before:
```Typescript
l = new LinePlot();
l.project("x", fn, scale)
 .project("y", fn, scale)
 .project("stroke", fn, ...)
```
After:
```Tyepscript
l = new LinePlot();
l.x(fn, scale)
 .y(fn, scale)
 .style("stroke", fn, scale)
```

Before:
```Typescript
b = new BarPlot();
b.project("x", fn, scale)
 .project("y", fn, scale)
 .project("fill", fn, scale)
```
After:
```Typescript
b = new BarPlot();
b.value(fn, scale)
 .position(fn, scale)
 .style("fill", fn, scale)
```
Before:
```Typescript
s = new ScatterPlot();
s.project("x", fn, scale)
 .project("y", fn, scale)
 .project("fill", fn, scale)
 .project("r", fn, scale)
```
After:
```Typescript
s = new ScatterPlot();
s.x(fn, scale)
 .y(fn, scale)
 .style("fill", fn, scale)
 .attr("r", fn, scale)
```