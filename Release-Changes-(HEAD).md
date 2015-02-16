# v0.45.0

## Features

## Bugfixes

## API-Breaking Changes

* `ResizeBroadcaster` has been removed, and the `refresh` function has been renamed `forceRedraw` in `abstractComponent.ts`. We find that the user often has a better sense of when to redraw, and with an exposed API point for redraws, users should be able to write this implementation themselves. For example, the following is a way to replicate the original ResizeBroadcaster behavior on a pie chart that occupies the entire screen:

    var svg = div.append("svg").attr("height", 500);
    var plot = new Plottable.Plot.Pie().addDataset(data).project("value", "value").renderTo(svg);
    window.addEventListener('resize', function(event) {
        var svgElem = svg[0][0];
        plot.forceRedraw(svgElem.getAttribute("width"), svgElem.getAttribute("height"));
    });

### Typescript API Breaks

## Other notes

## Upgrade Instructions

## Future Changes

### Release Song
