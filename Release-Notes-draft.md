## Features
### Legend upgrades
`HorizontalLegend` and `Legend` have been merged into a single class, `Legend`.
`Legend` now features a `maxEntriesPerRow(<number>)` API point; setting `maxEntriesPerRow(Infinity)` on a `Legend` will replicate the behavior of `HorizontalLegend`.
`Legend` also features a `getEntry(<Point>)` method, which can be used to retrieve the `Legend` entry under a given point. This method should be useful in implementing custom `Interaction` behavior on `Legend`.


### etc
* The `foreground`, `background`, and `hitBox` containers on `Component` have been exposed through getters.  This is to hopefully ease users if they wanted to create their own custom interactions.

A Plottable object's ID can now be retrieved through the `getID()` API call. The IDs are unique per loading of the Plottable library.

* Bars in ClusteredBar plots are given a default width if they use a points-mode OrdinalScale to determine position or a QuantitativeScale.  Please note that ClusteredBars do not react well on QuantitativeScales

## Bugfixes
* Components now start off with no defined width / height and will only render if a width / height are set.  This is to prevent bugs that may occur if the component is setup, anchored, but not given space.

## API Breaks

### Typescript API Breaks

## Other notes

## Upgrade Instructions

## Future Changes

### Release Song
