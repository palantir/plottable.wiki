# 0.31.0
### Features
* Stacked Bar plots now support negative values as shown below:
![](https://cloud.githubusercontent.com/assets/8551049/4413921/6c0c91ea-450d-11e4-9632-8ec885f76ff6.png)
As seen in the first plot, negative values will be stacked below the 0 baseline in dataset order and positive values are stacked above the 0 baseline in dataset order.
* Appending to the above, stacked bar plots are also supported horizontally in the same manner.
* The orientation of `Label`s can be set using the `orient()` call.
* Places in the public API that accept an `Object` or `null` as a special argument will now generally treat `false`-y values as `null`; see PR #983

### Bugfixes


### API Breaks
* Setters for `Axis.width` and `Axis.height` do not longer exist. Use `Axis.gutter` instead of them to control dimensions.


#### Typescript-only API Breaks


# 0.32.0
### Features

### Bugfixes


### API Breaks


#### Typescript-only API Breaks
