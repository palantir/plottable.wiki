### Description
A radial axis is essentially an axis with any angle orientation, not just a cardinal angle orientation.  It is default to start in the center of the svg area.  Crucial to the design of https://github.com/palantir/plottable/wiki/Radial-Axis-Group-Design-Doc-v2

### Example Usage
```
function makeExampleRadialAxis(svg) {
  var rScale = new Scale.Linear().domain([0, 5]);
  var radialAxisGroup = new Plottable.Axis.Radial(rScale, Math.PI / 2)
                                          .renderTo(svg);
}
```

### Visualization
The hope is to have this axis is to look the same as the current implementation of axes just rotated accordingly and at the center

### V1
* Given a rScale and an angle, draw the line.
* Draw the ticks on the axis

Drawing the tick labels will be incredibly difficult due to text rotations as well as fitting them.  (If we can avoid drawing these labels at all it'd be great since the labels could be clumped, being useless anyways).  Also, for a v1, multiple r scales have not been considered greatly.

### Parent Class
**Choice: Component**

RadialAxis might be theoretically able to extend from Axis, however Axis only considers the cardinal directions for orientations.  RadialAxis might be able to be clumped into Axis or take over.

### Constructor Signature
**(rScale: Abstract.Scale<R, number>, angleOrientation: number)**

Uses a scale to figure out tick logic and an angleOrientation to orient the axis. 

### Instance Variables
**protected**

rScale - scale to map numeric radial values to pixels away from the center

angleOrientation - the orientation of the radial axis

baseline - the baseline of the axis

### Methods
**public**

remove - removes the element and detaches this plot from the scales' listeners
```
remove()
  let parent remove this component
  deregister this component from scales
```

angleOrientation - gets current angle orientation

`angleOrientation() { return this angleOrientation } `

angleOrientation - set current angle orientation

`angleOrientation(angle: number) { set this angleOrientation to angle } `

**protected**

requestedSpace - say that amount of space offered is enough

`requestedSpace() { return saying space is enough, no more is needed }`

rescale - render this if rescale is announced

`rescale() { render this }`

computeLayout - compute the layout and set the range of the rScale

```
computeLayout()
  let parent compute layout
  set rScale's range from 0 to (minimum of width and height) / 2
```

doRender - set the theta range and draw the axis lines

```
doRender()
  for the baseline, apply selection attributes from generateBaselineAttrHash
```

generateBaselineAttrHash - create an attribute hash for the baseline

```
generateBaselinAttrHash()
  create hash object baselineAttrHash
  set origin to 0, 0
  set endpoint to angledOffset given this angleOrientation and radius
  set stroke color to black
  set transform to translate origin to center of renderArea
```