# 0.32.0
### Features
* Added the ability to set `Axis.Category` tick label angle. This changes the orientation of the Category Axis tick labels to be horizontal(0°), vertical-left (-90°), or vertical-right (90°). Note that this feature is not yet fully supported, and currently only expected to produce good results for 4-digit strings, e.g. "2001" and "2014". Otherwise, use at your own risk.

### Bugfixes


### API Breaks
* abandon `vertical-right/vertical-left` input for `Label.orient`. Accepted values are `horizontal/left/right`.

#### Typescript-only API Breaks
