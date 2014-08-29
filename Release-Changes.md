# 0.27.0
### Features


### Bugfixes
* Stacked Areas now exist!  Usage is very similar to Stacked Bar plots.
* Stacked Bars now have an animation.  Just call animate(true) when you create your Stacked Bar plot.
* Stacked Bar plots can be plotted horizontally.  There is a third argument signaling if the plot is vertical or not.  It default to true, but if you want it to be horizontal, set it to false.
* Clustered Bar plots can also be plotted horizontally similarly to Stacked Bar plots.  Just set the third argument to false specifying the plot is not vertical.  It is vertical by default.

### API Breaks

#### Typescript-only API Breaks
* Default animators and its subclasses return the primitive number type in the duration/delay calls instead of the Number type