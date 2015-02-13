# v0.44.0

## Features
* Setting a reversed domain on a `Scale.Time` will now throw an error.

## Bugfixes
* Components are now hidden when the SVG is hidden in Firefox ([#1033](https://github.com/palantir/plottable/issues/1033)).
* AreaPlot and LinePlot now retain their respective path classes after class is set via a project call ([#1286](https://github.com/palantir/plottable/issues/1286)).
* `Interaction.Drag`'s `dragend()` call is now constrained within its `Component`'s hitbox ([#1445](https://github.com/palantir/plottable/issues/1445)).
* The `end-tick-mark` class is now accessible on TimeAxis end ticks ([#1575](https://github.com/palantir/plottable/issues/1575)).
* TimeAxis rendering issues have been fixed ([#1609](https://github.com/palantir/plottable/issues/1609)).

## API-Breaking Changes
* As per the migration to use the "type" structure, the `TimeAxisConfiguration` interface has been converted to just be an aliased type of a `TimeAxisTierConfiguration` array.  Thus the `TimeAxisConfiguration` no longer has a "tierConfiguration" parameter that holds the array.
* The `listenable` field of a `Broadcaster` has been made private (and renamed to `_listenable`).

### Typescript API Breaks
* As of now, we are now incorporating features from Typescript 1.4 that did not exist in Typescript 1.3.  As a result, our library is now incompatible with Typescript 1.3.
* Many "interfaces" have been converted to the more simpler "type" structure using the type aliasing feature introduced in Typescript 1.4 (http://blogs.msdn.com/b/typescript/archive/2015/01/16/announcing-typescript-1-4.aspx), and thus cannot be extended or implemented as an interface would be.
#### `Broadcaster` changes:
* The `Listenable` type has been removed, and `Broadcaster`s can now broadcast about arbitrary types.
* `Broadcaster`s now use generics to specify what they are broadcasting about; for example, a `Broadcaster<Dataset>` will pass a `Dataset` to its callbacks.
* The `listenable` field of a `Broadcaster` has been made private (and renamed to `_listenable`).

## Other notes
* Typescript users - Union typing has now been introduced into the library as it is introduced in Typescript 1.4 (http://blogs.msdn.com/b/typescript/archive/2015/01/16/announcing-typescript-1-4.aspx).  This gives us a bit more flexibility in how we write and design our API endpoints.

## Upgrade Instructions
* If you were using a `TimeAxisConfiguration` object to store your tier configurations, they no longer have the configurations stored in a "tierConfiguration" parameter.  Instead the `TimeAxisTierConfigration` array is instead itself a `TimeAxisConfiguration`.
* Typescript users - Please upgrade to Typescript 1.4
* Typescript users - Remove any references to the `Listenable` type. `Broadcaster`s should be initialized with a generic type corresponding to what they are broadcasting about.

## Future Changes

### Release Song
