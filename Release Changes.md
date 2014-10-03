# 0.32.0
### Features
* Added the ability to set `Axis.Category` tick label angle. This changes the orientation of the Category Axis tick labels to be horizontal(0°), vertical-left (-90°), or vertical-right (90°). Note that this feature is not yet fully supported, and currently only expected to produce good results for 4-digit strings, e.g. "2001" and "2014". Otherwise, use at your own risk.
* Missing values in data for clustered bars are now officially supported.  Also, unsorted values are also now supported.  For this example data,
```
var data1 = [{name: "jon", y: 1, type: "q1"}, {name: "dan", y: 2, type: "q1"}, {name: "zoo", y: 1, type: "q1"}];
var data2 = [{name: "jon", y: 2, type: "q2"}, {name: "dan", y: 4, type: "q2"}];
var data3 = [{name: "dan", y: 15, type: "q3"}, {name: "zoo", y: 15, type: "q3"}];
return [data1, data2, data3];
```
The missing values are thought of to be 0 and results in the following plot:
![screen shot 2014-09-30 at 4 21 11 pm](https://cloud.githubusercontent.com/assets/1448299/4500491/653c6864-4a93-11e4-8886-ff61c76955c1.png)

* `undefined` and `NaN` values will now be skipped on `Plot.Line` and `Plot.Area`. A gap will be drawn instead:
![screen shot 2014-10-02 at 6 21 40 pm](https://cloud.githubusercontent.com/assets/1440449/4500867/241bc4ac-4a9c-11e4-9b1d-7b6b87b72053.png)
* The total animation duration on `Animator.IterativeDelay` can be set with `maxTotalDuration(maxDuration)` (defaults to 600ms).
* Missing values in data for stacked bars are now officially supported.  Also, unsorted values are also now supported.  For this example data,
```
var data1 = [{name: "jon", y: 1, type: "q1"}, {name: "dan", y: 2, type: "q1"}, {name: "zoo", y: 1, type: "q1"}];
var data2 = [{name: "jon", y: 2, type: "q2"}, {name: "dan", y: 4, type: "q2"}];
var data3 = [{name: "dan", y: 15, type: "q3"}, {name: "zoo", y: 15, type: "q3"}];
return [data1, data2, data3];
```
The missing values are thought of to be 0 and results in the following plot:
![screen shot 2014-10-03 at 11 08 06 am](https://cloud.githubusercontent.com/assets/1448299/4510227/3f704e6c-4b28-11e4-8e0c-428d71dfd7a2.png)

### Bugfixes


### API Breaks
* `Label.orient` no longer accepts `vertical-right/vertical-left`. Accepted values are `horizontal/left/right`.
* `Animator.IterativeDelay.iterativeDelay` has been changed to  `Animator.IterativeDelay.maxIterativeDelay`.The actual iteration delay is now calculated by following formula: `min(maxIterativeDelay(), max(maxTotalDuration() - duration(), 0) / <number of iterations>)`
* Because of #897, one cannot project on "x" for stacked plots after adding a dataset.  This project should be done before until #897 is resolved.

#### Typescript-only API Breaks
