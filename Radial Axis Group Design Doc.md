### Description
A radial axis group is a bunch of axes that extends from a center point outward.  This will be needed for RTheta plots as they will need an axis attached to the plot at some point.

### Example Usage
```
function makeExampleRadialAxisGroup(svg) {
  var rScale = new Scale.Linear().domain([0, 5]);
  var thetaScale = new Scale.Ordinal().domain(["Essays", "Quizzes", "Exams"]);
  var radialAxisGroup = new Plottable.Axis.RadialGroup(rScale, thetaScale)
                                          .renderTo(svg);
}
```

### Visualization
The hope is to have these axes look the same as the current implementation of axes with the only variation being that they are rotated.  This will prove difficult for labels, so design help will be needed to sort how labels should be shown.

### V1
* Given a rScale and a thetaScale, draw the lines accordingly.
* Draw the ticks on the axes

Drawing the tick labels will be incredibly difficult due to text rotations as well as fitting them.  (If we can avoid drawing these labels at all it'd be great since the labels could be clumped, being useless anyways).  Also, for a v1, multiple r scales have not been considered greatly.

### Parent Class
**Choice: Component**

RadialAxisGroup might be theoretically able to extend from Axis, however Axis only considers the cardinal directions for orientations.  Also, RadialAxisGroup is a group of axes instead of being a singular axis.  Maybe trickery can be done to have the hierarchy make more sense, but this is what I have for now.

### Constructor Signature
**(rScale: Abstract.Scale<R, number>, thetaScale: Scale.Ordinal)**

Should be using scales that will likely be attached to whatever RTheta plot will use this axis group.  Note this does not handle the multiple r scale case.  That bridge will be built when we need to cross it.

### Instance Variables
**protected**

rScale - scale to map numeric radial values to pixels away from the center

thetaScale - scale to map the domain to angles across the circle

### Methods
**public**

remove - removes the element and detaches this plot from the scales' listeners
```
remove()
  let parent remove this component
  deregister this component from scales
```

**protected**

requestedSpace - say that amount of space offered is enough

`requestedSpace() { return saying space is enough, no more is needed }`

rescale - render this if rescale is announced

`rescale() { render this }`

computeLayout - compute the layout and set the range of the rScale

```
computeLayout() {
  let parent compute layout
  set rScale's range from 0 to (minimum of width and height) / 2
```

doRender - set the theta range and draw the axis lines

```
doRender() {
  set range of thetaScale from 0 to maximum useful theta value
  set data of baselines to thetaScale domain
  for each baseline, apply selection attributes to have lines drawn
}
```

generateBaselineAttrHash - create an attribute hash for each baseline

```
generateBaselinAttrHash() {
  create hash object baselineAttrHash
  set origin to 0, 0
  set endpoint to angledOffset given theta and radius
  set stroke color to black
  set transform to translate origin to center of renderArea
}
```