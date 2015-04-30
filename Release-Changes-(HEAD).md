# v0.55.0
## Features

### `Interaction.PanZoom` Revamp
Going along with our rework of our interactions, `Interaction.PanZoom` was the last one on the list.  It has now been successfully adjusted to use our architecture, but more importantly, we have revamped it so that it interacts a lot better with Plottable, giving us benefits like bugfixes and room for new features.

The usage is still
```typescript
// xScale or yScale can be set to null to only enable pan or zoom in one of the two scales
var panZoomInteraction = new Plottable.Interaction.PanZoom(xScale, yScale);
plot.registerInteraction(panZoomInteraction);
```

## Bugfixes
* `Interaction.PanZoom` now works well when attaching a `Scale.ModifiedLog` to it.
* Registering `Interaction.PanZoom` before the plot has rendered does not break.

## API-Breaking Changes and Upgrade Instructions

## Typescript-only API-Breaking Changes

## Other notes

### Release Song
