# v1.1.0
## Features

### `Plots.Pie`
* `.entitiesAt()` is now supported on `Plots.Pie` for retrieving `Entities` under a `Point`. This allows for things like selecting slices of a pie.

Example usage:
```Typescript
clickInteraction.onClick((p: Point) {
  var entities = piePlot.entitiesAt(p);
  if (entities.length > 0) {
    var slice = entities[0];
    console.log(slice.datum);
    // anything else based on the contents of the Entity
  }
});
````
Try it out: [Fiddle](http://jsfiddle.net/s8bp8gcm/)
  
![image](https://cloud.githubusercontent.com/assets/1175041/8382767/f0a9cc70-1be9-11e5-91ec-c26500143645.png)

* `.labelsEnabled()` is now supported on `Plots.Pie`. ([Fiddle](http://jsfiddle.net/s8bp8gcm/))

![image](https://cloud.githubusercontent.com/assets/1175041/8221851/7a504a5e-1518-11e5-93ad-77e1708f4c87.png)

### `Plots.Segment`
This plot type allows for the arbitrary creation of line segments. ([Fiddle](http://jsfiddle.net/7agnnvzw/))
![screen shot 2015-06-26 at 1 53 03 pm](https://cloud.githubusercontent.com/assets/1440449/8387085/cec504e6-1c0a-11e5-8efe-a744be1adc67.png)

### Disabling and Re-enabling `Interaction`s
The `enabled()` API point has been added to `Interaction`s:
```Typescript
/**
 * Gets whether this Interaction is enabled.
 */
public enabled(): boolean;
/**
 * Enables or disables this Interaction.
 */
public enabled(enabled: boolean): Interaction;
```

`enabled(false)` can be used to temporarily disable an `Interaction`, and `enabled(true)` to re-enable it. One application of this API point is to combine `Interactions` that would otherwise have conflicting inputs.

Example: http://jsfiddle.net/0dvhgsw6/

## Performance 

### Stacked Bar and Stacked Area
Testing on 5000 points on bar plot
- Before: http://jsfiddle.net/r44qLe06/3/ `11793.249ms`
- After: http://jsfiddle.net/r44qLe06/2/ `1377.659ms`

### Bar Plot pan Zoom
Testing for Stacked Bar with 50 bars and 10 stacked segments
- Before: http://jsfiddle.net/aycxz2ap/5/ `660 ms`
- After: http://jsfiddle.net/aycxz2ap/6/ `20 ms`

### Closest Point
Testing for 1471 points on a scatter plot
- Before: http://jsfiddle.net/9emes3ud/11/ `660ms`
- After: http://jsfiddle.net/4yhqauh2/ `1.5ms`


## Bugfixes

## Other notes

### Release Song


# Not yet merged
### Plot Pan Zoom (on top of the bar plot pan zoom above) 
Testing for 8000 points on a scatter plot
- Before: http://jsfiddle.net/rk0sx69o/8/ `175 ms`
- After: http://jsfiddle.net/rk0sx69o/7/ `3 ms`
