## Improvements

* Canvas Renderer (!)
* Improved performance across the board

## Changes

* Module format
  * Typescript consumers "named imports" thing
* d3v4
  * tons of stuff here
* HTML components/classnames all changed
  * we can try to make a list of things that have changed? or just ask users to re-inspect (mostly affects Slate)
* Removed bower (maybe)?
  * our upgrade story here is "use npm instead"
* drop ie9 support
  * our upgrade story here is "don't use ie9"

Instead of using SVG width/height attributes, use CSS to set the renderTo target's dimensions.