# 0.28.0
### Features


### Bugfixes

### API Breaks
* Plottable.Animator.Default -> Plottable.Animator.Base

#### Typescript-only API Breaks
* Typing Refactor: Many Plottable classes, including Scales and Plots, now use paramaterized types. For example:

`Abstract.Scale` -> `Abstract.Scale<D,R>` where `D` indicates the type of the domain and `R` indicates the type of the range. Some examples follow:
`Scale.InterpolatedColor` has type `Scale<number,string>`
`Scale.Quantitive<D>` has type `Scale<D,number>`. You might thing it should be `Scale<number,number>`, but it is actually parameterized because a `Scale.Time` is a `QuantitiveScale`
`Scale.Ordinal` has type `Scale<string,number>`.



* Plottable.Plot.StackedBar no longer extends from Plottable.Plot.NewStyleBarPlot