This page is to track strategic goals for Plottable for the rest of 2014.

## Interactions
Interactions have been in need of a major re-architecturing. [#754](http://github.com/palantir/plottable/issues/754) Was created to track this problem, but the issue is more strategic than that. There are two main facets of the problem:
* **API**: How do we make Interactions easy and logical for users to use? What's the appropriate level of user expertise to assume?
* **Implementation**: How should `Interaction`s be built to maintain Plottable's principles of modularity and flexibility?

There will be a wiki page to address this issue in more detail.

## API Cleanup
There's a number of places where we have built functionality or features with the intention of upgrading them later, or better integrating them with the rest of Plottable. Often, we don't go back for these features in a timely manner. The API cleanup manifests as large architectural points (`NewStylePlot` : [#1002](http://github.com/palantir/plottable/issues/1002)), but also as smaller issues like [#870](http://github.com/palantir/plottable/issues/870), [#967](http://github.com/palantir/plottable/issues/967), and [#1037](http://github.com/palantir/plottable/issues/1037).