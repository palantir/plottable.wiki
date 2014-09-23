```
l = new LinePlot()

l.project("x", fn, scale)
 .project("y", fn, scale)
 .project("stroke", fn, ...)

l.x(fn, scale)
 .y(fn, scale)
 .style("stroke", fn, scale)

b = new BarPlot()
b.project("x", fn, scale)
 .project("y", fn, scale)
 .project("fill", fn, scale)

b.value(fn, scale)
 .position(fn, scale)
 .style("fill", fn, scale)

s = new ScatterPlot()
s.project("x", fn, scale)
 .project("y", fn, scale)
 .project("fill", fn, scale)
 .project("r", fn, scale)

s.x(fn, scale)
 .y(fn, scale)
 .style("fill", fn, scale)
 .attr("r", fn, scale)
```