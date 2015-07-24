Plottable v1.4.0 is the first version to use Typescript 1.5. Some one-time steps may be required to update your build environment:

## Using Plottable in your project with Typescript 1.5
Remove **touch-events.d.ts** from your project's **tsd.json** file. Typescript 1.5 comes with definitions for touch events, so the outside definitions are no longer needed.

## Developing for Plottable with Typescript 1.5
Run `npm install` in the Plottable directory to get the latest version of the grunt tools.

---

## Using Plottable in your project with *Typescript 1.4*
There shouldn't be any updates required in this case, other than making sure that you have an older version of **touch-events.d.ts** in your **tsd.json** file (the latest version of the definitions is actually [an empty file](https://github.com/borisyankov/DefinitelyTyped/blob/master/touch-events/touch-events.d.ts), because Typescript 1.5 includes the definitions).