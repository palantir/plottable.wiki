This page lists style guidelines for release notes.

* Whenever a Plottable class is mentioned, the actual name should be used, surrounded by backtick quotes ( \` ). While somewhat clunky to read, this approach avoids confusion.
  - Ex: "`Plot.Line`" rather than "line plot", "`Scale`s" rather than "scales", etc.
  - One exception is when referring to `Bar` plots in general, in which case "`Bar` plots" is used to avoid having to list all the different types.

# Structure of release notes

Good (morning/afternoon/evening),

< short summary of release changes >

##Features
### Feature 1
< description >

### Feature 2
< description >

## Bugfixes
* Fix 1 (ticket number)
* Fix 2 (ticket number)
* ...

## API-Breaking Changes
* Breaking Change 1
* Breaking Change 2

### Typescript API Breaks
 * Breaking changes only in Typescript

## Upgrade Instructions
* < steps to address Breaking Change 1 >
* < steps to address Breaking Change 2 >
