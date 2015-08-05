## Features
#### Short Scale Formatter
Creates a formatter for values that displays abbreviated values and uses standard short scale suffixes.

For example `1 200 000` can be abbreviated to `1.2M`.

The available suffixes are
- K - thousands - 10 ^ 3
- M - millions - 10 ^ 6
- B - billions - 10 ^ 9
- T - trillions - 10 ^ 12
- Q - quadrillions - 10 ^ 15


#### API for Key Release Event Handler
```onKeyRelease(keyCode, callback)``` registers ```callback``` to be triggered when the key associate with ```keyCode``` is released

```offKeyRelease(keyCode, callback)``` unregisters ```callback``` to be triggered when the key associate with ```keyCode``` is released

demo: http://jsfiddle.net/ztsai/5c6djgco/4/

#### Setting symbol opacity on Legends
Users can now set the opacity of the symbols on a Legend to be either a constant value or to be a function.

API Additions:
```typescript
/**
 * Gets the opacity of the symbols of the Legend.
 *
 * @returns {(datum: any, index: number) => number}
 */
symbolOpacity(): (datum: any, index: number) => number;

/**
 * Sets the opacity of the symbols of the Legend.
 *
 * @param {number | ((datum: any, index: number) => number)} symbolOpacity
 * @returns {Legend} The calling Legend
 */
symbolOpacity(symbolOpacity: number | ((datum: any, index: number) => number)): Legend;
```

Thanks to **[@yqlu](https://github.com/yqlu)** for this feature!

Try it out: http://plnkr.co/edit/nyEuE8L7rekfoftjeOSt?p=preview

## Bugfixes

## Deprecations

## New API points