## Features
### Legend upgrades
* `HorizontalLegend` and `Legend` have been merged into a single class, `Legend`.

* `Legend` now features a `maxEntriesPerRow(numEntries)` API point. The `Legend` will draw at most *numEntries* entries per row, although it may draw fewer if the space is constrained. Setting `maxEntriesPerRow(Infinity)` on a `Legend` will replicate the behavior of `HorizontalLegend`.

* `Legend` also features a `getEntry(<Point>)` method, which can be used to retrieve the `Legend` entry under a given point. This method should be useful in implementing custom `Interaction` behavior on `Legend`.

* The order of entries on a `Legend` can now be set using the `sortFunction()` method, which takes a compareFunction similar to that supplied to [the native `sort` function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/sort). Example comparators:
```Javascript
function alphabetize(a, b) {
  return (a < b) ? -1 : 1;
}
```
```Javascript
function reverseDomain(a, b) {
  var domain = colorScale.domain();
  return domain.indexOf(b) - domain.indexOf(a);
}
```

### Other features
* The `foreground`, `background`, and `hitBox` Selections on `Component` can now be retrieved with `foreground()`, `background()`, and `hitBox()`.

A Plottable object's ID can now be retrieved through the `getID()` API call. The IDs are unique per loading of the Plottable library.

* Bars in ClusteredBar plots are given a default width if they use a points-mode OrdinalScale to determine position or a QuantitativeScale.  Please note that ClusteredBars do not react well on QuantitativeScales

## API Breaks

### Typescript API Breaks

## Other notes

## Upgrade Instructions

## Future Changes

### Release Song
