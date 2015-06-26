# v1.1.0
## Features

* `.entitiesAt()` is now supported on `Plots.Pie` for retrieving `Entities` under a `Point`.
* `.labelsEnabled()` is now supported on `Plots.Pie`.
  ![image](https://cloud.githubusercontent.com/assets/1175041/8221851/7a504a5e-1518-11e5-93ad-77e1708f4c87.png)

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

## Performance improvements
- Stacked 

## Bugfixes

## Other notes

### Release Song
