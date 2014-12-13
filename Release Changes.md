# v0.39.0

## Features
* The foreground, background, and hitBox containers have been exposed through getters on components.  This is to hopefully ease users if they wanted to create their own custom interactions.
* The id's of Plottable Objects are now exposed through getters.  An id is a unique number given to a Plottable Object upon instantiation.  This may be useful to identify between Plottable Objects in your Plottable code.
* Bars in ClusteredBar plots are given a default width if they use a points-mode OrdinalScale to determine position or a QuantitativeScale.  Please note that ClusteredBars do not react well on QuantitativeScales
* `Legend.maxEntriesPerRow` specifies max number for one legend row. To make vertical legend, set this value to 1.
* `Legend.sortFunction` specifies a comparator to sort entries in legend. It does not change order of underlaying domain.

## Bugfixes
* For scales attached to plots to figure out their domain, an extent calculation on plots is used.  The extent calculation now uses datasetKeysInOrder to keep the extent calculation in accordance with the dataset order instead of using the keys from key2PlotDataset
* Components now start off with no defined width / height and will only render if a width / height are set.  This is to prevent bugs that may occur if the component is setup, anchored, but not given space.
* Components inside a group are aligned within the entire group space.
* `automaticallyAdjustXScaleOverVisiblePoints/automaticallyAdjustYScaleOverVisiblePoints` works on `StackedBar/StackedArea`.

## API Breaks
* Functionality of `Legend` and `HorizontalLegend` has been merged to one component `Legend`. By default `Legend` is horizontal.

### Typescript API Breaks

## Other notes
* As Typescript got upgraded to v1.3 a few weeks ago, we have upgraded our compiler to their updated compiler.  This allows us to pick up Typescript's new features, specifically usage of the protected keyword.  The protected keyword is to reduce the scope of certain variables/functions to be only used within a type hierarchy.  After sweeping our codebase, appropriate functions/variables that were public are now made protected.  As a result, our codebase is not back-compatible with the old compiler.

## Upgrade Instructions

## Future Changes

### Release Song
