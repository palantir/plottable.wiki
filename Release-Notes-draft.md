Good afternoon,

This release features a number of upgrades to `Legend`.

## Legend upgrades
* `HorizontalLegend` and `Legend` have been merged into a single class, `Legend`.

* `Legend` now features a `maxEntriesPerRow(numEntries)` API point. The `Legend` will draw at most *numEntries* entries per row (default 1), although it may draw fewer if the space is constrained. Setting `maxEntriesPerRow(Infinity)` on a `Legend` will replicate the behavior of `HorizontalLegend`.

* `Legend` also features a `getEntry(<Point>)` method, which can be used to retrieve the `Legend` entry under a given point. This method should be useful in implementing custom `Interaction` behavior on `Legend`; see "API-Breaking changes and Upgrade Instructions", below.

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

## Other features
* The `foreground`, `background`, and `hitBox` Selections on `Component` can now be retrieved with `foreground()`, `background()`, and `hitBox()`.

* A Plottable object's ID can now be retrieved through the `getID()` API call. The IDs are unique per loading of the Plottable library.

## Bugfixes
* `Component`s in a `Group` now respect the alignments set using `xAlign()` and `yAlign()` ([#1255](https://github.com/palantir/plottable/issues/1255)).
* `automaticallyAdjustXScaleOverVisiblePoints` and `automaticallyAdjustYScaleOverVisiblePoints` now work on `Plot.StackedBar` and `Plot.StackedArea`.

## Typescript Upgrade
One month ago, Typescript 1.3 [was released](http://blogs.msdn.com/b/typescript/archive/2014/11/12/announcing-typescript-1-3.aspx). We have now upgraded to the 1.3 compiler to take advantage of its new features, in particular the **protected** keyword. We have now changed class fields to the **protected** scope where appropriate. If you are developing on Plottable, please be sure to upgrade to Typescript 1.3.

## API-Breaking changes and Upgrade Instructions
* `HorizontalLegend` has been merged into `Legend`. All uses of `HorizontalLegend` should be replaced with `Legend`. You will need to call `maxEntriesPerRow(Infinity)` on the `Legend` to get the behavior of `HorizontalLegend`.
* `Legend` no longer has built-in API points for setting click and hover callbacks. While this structure was convenient, the correct way to build click and hover interactivity is using `Interaction`s, not by attaching the logic to `Legend`. Click interactivity on Legend can be reconstructed as follows:
```Javascript
var click = new Plottable.Interaction.Click();
click.callback(function(point) {
  var entry = legend.getEntry(point);
  if (!entry.empty()) {
    // entry is a D3 selection, so apply classes, etc
    ...
    var data = entry.data()[0]; // retrieve the data
    ...
  }
});
legend.registerInteraction(click);
```
* We plan to extend the capabilities of `Interaction.Hover` to `Legend` shortly. For details on a workaround, please contact us.

### Release Song
[The Legend of Zelda Main Theme Medley](https://www.youtube.com/watch?v=qkYSuWSPkHI)