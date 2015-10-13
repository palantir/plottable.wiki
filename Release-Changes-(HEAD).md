
## Features
### `componentAt()` on `Table`
Users can now get the `Component` at a given row and column index in a `Table` using `componentAt()`:
```Typescript
public componentAt(rowIndex: number, columnIndex: number): Component;
```
This method returns `null` if no `Component` exists at the specified position.

Try it out: http://jsfiddle.net/o0gqk349/

## Bug Fixes
