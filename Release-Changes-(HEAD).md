# v0.47.0

## Features
### `Dispatcher.Touch`
`Dispatcher.Touch` has been added. This `Dispatcher` reports the first touch position relative to the `<svg>` on `touchstart`, `touchmove`, and `touchend` events. Example usage:
```Javascript
```

### Events passed to `Dispatcher` callbacks.
`Dispatcher` callbacks are now passed the original `Event` object, to allow for more customization of behavior. One example might be to call `preventDefault()` to suppress text-selection or other behavior.

## Bugfixes
* `Scale.Time` no longer locks up if both ends of the domain are set to the same value ([#1689](https://github.com/palantir/plottable/issues/1689)).

## API-Breaking Changes

## Other notes

## Upgrade Instructions

## Future Changes

### Release Song
