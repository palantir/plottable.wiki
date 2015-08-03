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


## Bugfixes

## Deprecations

## New API points