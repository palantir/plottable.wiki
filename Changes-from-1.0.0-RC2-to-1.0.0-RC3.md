# Api Changes

## `public _methodNameHere` methods
The following public underscored methods (a.k.a. package protected) have been changed:
- `getAnimator()` on `StackedAreaPlot` is now `protected` (inline with all the classes in the inheritance tree)
- `_timeoutMsec` on the `rendererPolicy` is now `private`
- `_autoDomainIfAutomaticMode()` on the `QuantitativeScale` is now `protected`
