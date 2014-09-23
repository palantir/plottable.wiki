```
l = new LinePlot()

// before
l.project("x", fn, scale)
 .project("y", fn, scale)
 .project("stroke", fn, ...)

// after
l.x(fn, scale)
 .y(fn, scale)
 .style("stroke", fn, scale)

b = new BarPlot()

// before
b.project("x", fn, scale)
 .project("y", fn, scale)
 .project("fill", fn, scale)

// after
b.value(fn, scale)
 .position(fn, scale)
 .style("fill", fn, scale)

s = new ScatterPlot()
// before
s.project("x", fn, scale)
 .project("y", fn, scale)
 .project("fill", fn, scale)
 .project("r", fn, scale)

// after
s.x(fn, scale)
 .y(fn, scale)
 .style("fill", fn, scale)
 .attr("r", fn, scale)
```