This week, Plottable has made several functional and visual improvements to `InterpolatedColorLegend`s. We have also reverted a change to `Interactions.Pointer` in order to restore the pre-v1.14.0 behavior to tooltips.

## Features
### Visual Improvements to `InterpolatedColorLegend`
`InterpolatedColorLegend`s were previously drawn with swatches of color.  Now they have a gradient fill. This replaces swatches of color in the legend, which are no longer available for `InterpolatedColorLegend`.

![screen shot 2015-10-20 at 1 48 17 pm](https://cloud.githubusercontent.com/assets/7527733/10620685/4da26ac0-7731-11e5-9472-02ae6fdbab13.png)

Try it out: http://jsfiddle.net/j5b9f60c/57/

### Show Tooltip for `InterpolatedColorLegend` on Hover
Hovering over `InterpolatedColorLegend` shows the corresponding value for the hovered color


![screen shot 2015-10-22 at 5 55 44 pm](https://cloud.githubusercontent.com/assets/1817638/10682135/81b020e4-78e6-11e5-802f-4c08f350f2f2.png)


Try it out: http://jsfiddle.net/j5b9f60c/57/
## Bug Fixes

* Revert of changes introduced in v1.14.0 where points under an overlay are considered outside of the Component in `pointerMove`, `pointerExit`, and `pointerEnter`. We chose to revert this change due to undesired behavior with tooltips and are going to re-implement this in a more correct fashion in the near term future.  ([#2910](https://github.com/palantir/plottable/pull/2910))