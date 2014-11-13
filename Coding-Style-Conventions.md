Placing a wiki here to document the code style conventions that we have agreed upon moving forward.

Interface placement
* Interfaces should be placed at the top of a module, preferably in alpha order in case of collisions.

Returning Arrays
* Getters that return arrays currently just return the array directly, rather than a shallow copy (from `slice()`). We think this way of doing things is easier to reason about, but it might be worth changing later on.