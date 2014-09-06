# 0.28.0
### Features


### Bugfixes

### API Breaks
* `Plottable.Animator.Default` -> `Plottable.Animator.Base`
* `Plottable.DataSource` -> `Plottable.Dataset`
* The Util module is now underscored to the _Util module as they are not meant to be public facing, and functions / instance variables / interfaces that are not meant to be public facing are now underscored for protection.

#### Typescript-only API Breaks
Typing Refactor: Many Plottable classes, including Scales and Plots, now use paramaterized types. For example:

`Abstract.Scale` -> `Abstract.Scale<D,R>` where `D` indicates the type of the domain and `R` indicates the type of the range. Some examples follow:
* `Scale.InterpolatedColor` has type `Scale<number,string>`
* `Scale.Quantitive<D>` has type `Scale<D,number>`. You might think it should be `Scale<number,number>`, but it is actually parameterized because a `Scale.Time` is a `QuantitiveScale`
* `Scale.Ordinal` has type `Scale<string,number>`.

There were according changes for `Plot`s, e.g. `XYPlot` now has types `X,Y` (`XYPlot<X,Y>`). The `X` attribute is the type being projected on the `X` dimension, likewise for `Y`.

Typescript consumers will need to specify the types their scales and plots take. This will improve the ability of the compiler to detect type errors. As always, you can opt out by using anys. Here is an example of the new usage.
```
var plot: Plottable.Plot.Line<number, number>;
plot = new Plottable.Plot.Line<number, number>(data, xScale, yScale);
```


* Plottable.Plot.StackedBar no longer extends from Plottable.Plot.NewStyleBarPlot