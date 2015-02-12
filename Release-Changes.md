# v0.44.0

## Features

## Bugfixes
* `Interaction.Drag`'s `dragEnd()` call is now constrained within its `Component`'s hitbox ([#1445](https://github.com/palantir/plottable/issues/1445)).

## API-Breaking Changes
* As per the migration to use the "type" structure, the `TimeAxisConfiguration` interface has been converted to just be an aliased type of a `TimeAxisTierConfiguration` array.  Thus the `TimeAxisConfiguration` no longer has a "tierConfiguration" parameter that holds the array.

### Typescript API Breaks
* As of now, we are now incorporating features from Typescript 1.4 that did not exist in Typescript 1.3.  As a result, our library is now incompatible with Typescript 1.3.
* Many "interfaces" have been converted to the more simpler "type" structure using the type aliasing feature introduced in Typescript 1.4 (http://blogs.msdn.com/b/typescript/archive/2015/01/16/announcing-typescript-1-4.aspx), and thus cannot be extended or implemented as an interface would be.

## Other notes
* Typescript users - Union typing has now been introduced into the library as it is introduced in Typescript 1.4 (http://blogs.msdn.com/b/typescript/archive/2015/01/16/announcing-typescript-1-4.aspx).  This gives us a bit more flexibility in how we write and design our API endpoints.

## Upgrade Instructions
* If you were using a `TimeAxisConfiguration` object to store your tier configurations, they no longer have the configurations stored in a "tierConfiguration" parameter.  Instead the `TimeAxisTierConfigration` array is instead itself a `TimeAxisConfiguration`.
* Typescript users - Please upgrade to Typescript 1.4

## Future Changes

### Release Song
