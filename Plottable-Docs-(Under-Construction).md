Plottable.js is an open source library built on top of [D3.js|http://d3js.org/] for the purpose of providing an intuitive, pluggable, and scalable method to create charts from JavaScript data objects. 

What Plottable offers:
* the power of D3, but with an intuitive, less complex syntax 
* real-time drag and zoom interactions on linked charts with numerous data points
* modular and pluggable architecture
* optimized performance

Get started with Plottable at: [https://github.com/palantir/plottable] or [http://palantir.github.io/plottable/].

{toc}

h1.Plottable Concepts
Each Plottable chart consists of three main pieces:
* SVG element - an HTML5 scalable vector graphic tag that Plottable draws the chart into. 
* Table - a grid-based layout engine that handles positioning, sizing, and alignment of components.
* Components - objects that requires visual space and can be placed on a table (axes, labels, legends, gridlines, plots). 


Think of Plottable as a table within a svg element, where each cell in the table can draw a component or another table. For example, in the screenshot below, there is one table with 2 columns and 2 rows. Cell (0,0) holds a y-axis, cell (1,1) holds an x-axis, cell (0,1) holds the plot. Cell (1,0) is empty.  
!tablePlotConcept.png!

In JavaScript, we represent this table as an array of arrays like, {{[\[yAxis, line\], \[null, xAxis\]\]}}. 

If we wanted to add another data set with its own y-axis, we simply add another column to the table and merge that data into a component group. Cell (0,2) now holds the other y-axis and cell (1,2) is empty.
!tablePlotConcept2.png!

Because you can nest tables within other tables, you can imagine that there are many ways to layout a complicated chart. For example, you can have four tables nested inside one larger table. In this case, cell (0,0) is another table, with its own x and y-axes and data.
!tablePlotConceptNested.png!

Technically, you can create the same visualization without nesting, however, nesting makes things cleaner and more modular. 

h1.Using Plottable
While Plottable.js is developed in Typescript, it is released in JavaScript. We recommend familiarizing yourself with JavaScript before continuing. *For github pages, we can assume Javascript familiarity*

h2.Tutorial 1 - Creating a Basic Chart
In the following tutorial we will create a basic chart by plotting a numerical (x,y) data. Once we have plotted the data, we will then switch from a line plot to a circle (or scatter) plot.

The following is the html code that you'll need to run Plottable.
{code:html}
<html>
  <head>
    <title>Plottable Tutorial 1: A Basic Chart</title>

    <!-- use the Plottable css -->
    <link rel="stylesheet" type="text/css" href="http://palantir.github.io/plottable/plottable.css" />   

    <!-- import D3 -->
    <script src="http://d3js.org/d3.v3.min.js" charset="utf-8"></script> 

    <!-- import Plottable-->
    <script src="http://palantir.github.io/plottable/plottable.js"></script> 

    <!-- import the data file -->
    <script src="xyData.js"></script> 

    <!-- load the script that draws the chart -->
    <script src="basicChart.js"></script> 
  </head>
  <body>
    <!-- Plottable will draw the chart in the svg tag. --> 
    <!-- You must specify the ID attribute so that Plottable knows where to draw. --> 
    <!-- The width and height attributes are optional; by default svg tags occupy their entire container. -->
    <svg id="basicChart" width="640" height="480"/> 
  </body>

    <!-- ensure that this script will not run until the window has loaded -->
  <script> window.onload = makeBasicChart; </script>
</html>
{code}

As you can see in the html code above, the desired order of operations involves importing D3, importing Plottable, importing the data, and then loading the script to draw the chart. However, just because we specified this order in the html file, does not guarantee that the code will load in that order. Therefore, to ensure that our basicChart.js loads in the correct order, we end with {{window.onload = makeBasicChart}}, which generalizes to {{window.onload = function}} to ensure that the script will not run until the window has loaded.
*DM: This isn't totally correct... for Github I think we can take this kind of stuff as implied knowledge and not discuss it in the tutorial explicitly. Also as far as lingo goes, people don't call html "code"*


Now for the Plottable code. Before we get started, you need to create a new JavaScript file called {{basicChart.js}}. This is where we will write our script that draws the chart. 
# First we need to specify the scales. Plottable uses Scales to determine how to draw things to the screen. A Scale takes the data values (the domain) and maps them to the screen pixel values (the range). This is important because certain objects, such as axes and renderers, need to be drawn to the same scale in order to provide meaning to the chart.  
To specify a Scale in this example, we create two variables, an {{xScale}} and a {{yScale}} and set each of them to a linear scale (Linear is a Plottable object). Your code should look like:
{code:java}
function makeBasicChart() {
  var xScale = new Plottable.Scale.Linear();
  var yScale = new Plottable.Scale.Linear();
}
{code}
# Once we've specified the Scale, we need to set the axes locations. Again, we need two variables, an {{xAxis}} and a {{yAxis}} and we set each of those equal to {{XAxis}} and {{YAxis}} objects. 
## The {{XAxis}} class creates a horizontal Axis. Its constructor requires a Scale (in this case we use the xScale variable that we just created) and a String denoting the orientation. In this case, we will use a standard bottom orientation for the x-axis. 
## The {{YAxis}} class creates a vertical Axis. Its constructor requires a Scale (in this case we use the yScale variable that we just created) and a String denoting the orientation. In this case, we will use a standard left orientation for the y-axis.  
{code:java}
function makeBasicChart() {
  var xScale = new Plottable.Scale.Linear();
  var yScale = new Plottable.Scale.Linear();

  var xAxis = new Plottable.Axis.XAxis(xScale, "bottom");
  var yAxis = new Plottable.Axis.YAxis(yScale, "left");
}
{code}
# We now have enough information to create the renderer. In this case we want a line chart so we'll need the Line class. Line requires the following parameters: the dataset to render, an x scale and a y scale. 
{code:java}
function makeBasicChart() {
  var xScale = new Plottable.Scale.Linear();
  var yScale = new Plottable.Scale.Linear();

  var xAxis = new Plottable.Axis.XAxis(xScale, "bottom");
  var yAxis = new Plottable.Axis.YAxis(yScale, "left");

  var renderer = new Plottable.Plot.Line(xyData, xScale, yScale);
}
{code}
# Finally, we need to put all the pieces together to create a chart. To do this we will create a Table. (Check out [#Concept of Tables] to learn more about tables.) We want to create a basic chart, with a y-axis on the left side, an x-axis on the bottom, and the time series plotted within those boundaries. With this in mind, the first row of our Table is \[ yAxis, renderer\] (the yAxis is on the left and the renderer is next to it). The second row of our table \[ null, xAxis\]. Note that we need a null in the first column because otherwise the xAxis would not align underneath our renderer.
{code:java}
function makeBasicChart() {
  var xScale = new Plottable.Scale.Linear();
  var yScale = new Plottable.Scale.Linear();

  var xAxis = new Plottable.Axis.XAxis(xScale, "bottom");
  var yAxis = new Plottable.Axis.YAxis(yScale, "left");

  var renderer = new Plottable.Plot.Line(xyData, xScale, yScale);

  var chart = new Plottable.Component.Table([
                    [yAxis, renderer],
                    [null,  xAxis   ]
                  ]);
}
{code}
# We now have a table graphing our chart. The final step is drawing that chart on your screen. To do this we use the line {{chart.renderTo("#basicChart")}}. #basicChart says to look for the svg with the ID equal to "basicChart" and to draw the chart in that svg. If you look back at our original html code, you see that our svg has the ID "basicChart".
# The final code:
{code:java}
function makeBasicChart() {
  var xScale = new Plottable.Scale.Linear();
  var yScale = new Plottable.Scale.Linear();

  var xAxis = new Plottable.Axis.XAxis(xScale, "bottom");
  var yAxis = new Plottable.Axis.YAxis(yScale, "left");

  var renderer = new Plottable.Plot.Line(xyData, xScale, yScale);

  var chart = new Plottable.Component.Table([
                    [yAxis, renderer],
                    [null,  xAxis   ]
                  ]);

  chart.renderTo("#basicChart");
}
{code}
# You can now load the basicChart tutorial and see your chart.
!basicChart.png!

Plottable offers a multitude of different types of renderers. For example, if instead of a line renderer we want to display our chart with points, we can swap out the Line renderer for a Scatter renderer just by changing one line of code:
Instead of the line {{var renderer = new Plottable.Plot.Line(xyData, xScale, yScale);}} which specifies a Line renderer, we can use {{var renderer = new Plottable.Plot.Scatter(xyData, xScale, yScale);}} to create a Scatter renderer. If you save the code and refresh your page, the chart will now display the data in circles rather than as a line.
!basicChartCircle.png!


h2.Tutorial 2 - Customization with Projectors
h3. Projection and Accessors
Plots work by drawing each point of data and determining what it needs to do to draw that piece of data. Each type of plot has a specific set of visual properties, or *attributes*. For example, a Circle (or scatter) plot has attributes, x, y, fill, and radius. A Line plot has x and y.

If your JavaScript data object already has the correct property names, then you do not need to specify the data; Plottable picks it up automatically. For instance, the basicChart example above had data that was an array of \{x,y\} pairs:
{code:java}
var xyData = [
  {"x": 0, "y": 1},
  {"x": 0.11865740740740742, "y": 2},
  {"x": 0.11887731481481482, "y": 3},
  {"x": 1.1845949074074074, "y": 4},
  {"x": 1.2361342592592592, "y": 5},
  {"x": 1.2718402777777778, "y": 6},
  {"x": 4.949074074074074, "y": 7},
...
]
{code}

The name of the property is already {{x}}, which directly maps to the x values of a Line plot and the same is true of the y values. 

However, data is not usually that neatly formatted. For example, if your data is an object with the properties \{committer, days, total_commits, additions, deletions\}, Plottable cannot automatically determine the property for x and y. 

{code:java}
gitData = [
  {
    "committer": "derek",
    "day": 0,
    "total_commits": 0,
    "additions": 204,
    "deletions": 0
  },
  {
    "committer": "dan",
    "day": 0.11865740740740742,
    "total_commits": 1,
    "additions": 824,
    "deletions": 0
  },
  {
    "committer": "dan",
    "day": 0.11887731481481482,
    "total_commits": 2,
    "additions": 3,
    "deletions": 0
  },
...
]
{code}

We thus need a way to select which pieces of the data we want to use for each attribute. 

An *accessor* is a function that defines how to assign a piece of the data to a specific attribute. For example, if you want numbersOfCommits to be your y-axis, your accessor would be a function that takes each data point (or each object in the array) and returns the numberOfCommits for each point and uses that for the y values.  

A *perspective* is a view of the data. A perspective is essentially equivalent to the accessor plus the data source.

A *projector* is a function that takes a perspective and maps it onto a visualization (a projection). In other words, a projector is a scale; it determines how to correspond data to a visual property. 

In practice, the projector tells the renderer how to assign data to each attribute and what scale to use. Think of this as, {{Renderer.project(“attribute”, _howToGetThatAttribute_, scale)}}.



The next example will walk you through using projectors. Be sure to note that while the code is slightly different, we are really just accessing data in a different way, so the resulting chart will look the same as the one we previously created.

# As in the BasicChart example above, we start with the hmtl file. The only difference from the previous example is that we are using a different data file and the name of our javascript file is specific to this example. 
{code:html}
<html>
  <head>
    <title>Plottable Tutorial 2: Projectors</title>

    <link rel="stylesheet" type="text/css" href="http://palantir.github.io/plottable/plottable.css" />

    <script src="http://d3js.org/d3.v3.min.js" charset="utf-8"></script>
    <script src="http://palantir.github.io/plottable/plottable.js"></script>
    <script src="gitData.js"></script>
    <script src="customProjectors.js"></script>
  </head>
  <body>
    <svg id="customProjectorChart" width="640" height="480"/>
  </body>
  <script> window.onload = makeCustomProjectorChart; </script>
</html>
{code}
# Create a new JavaScript file called {{customProjectors.js}}. The first several lines of our code are exactly the same as in the previous example: we specify a linear scale, and denote where to place the axes. 
{code:java}
function makeCustomProjectorChart() {
  var xScale = new Plottable.Scale.Linear();
  var yScale = new Plottable.Scale.Linear();

  var xAxis = new Plottable.Axis.XAxis(xScale, "bottom");
  var yAxis = new Plottable.Axis.YAxis(yScale, "left");
}
{code}
# We now have enough information to evoke the Line Renderer class. Recall that the Line Renderer requires the following parameters: the dataset to render, an x scale and a y scale. 
{code:java}
function makeCustomProjectorChart() {
  var xScale = new Plottable.Scale.Linear();
  var yScale = new Plottable.Scale.Linear();

  var xAxis = new Plottable.Axis.XAxis(xScale, "bottom");
  var yAxis = new Plottable.Axis.YAxis(yScale, "left");
  var renderer = new Plottable.Plot.Line(gitData, xScale, yScale);
}
{code}
# Since our data is not obviously mapped to x and y values, we need a function to define how to assign a piece of our data to a specific attribute. In other words, we need an accessor. 
{code:java}
function getXDataValue(d) {
    return d.day;
  }
{code}
The above code says that for every data point d, return the "day" value from that data point. So if we look at the first item in our dataset
{code:java}
  {
    "committer": "derek",
    "day": 0,
    "total_commits": 0,
    "additions": 204,
    "deletions": 0
  },
{code}
The accessor function would return 0 since that first data object has 0 as the day value.
# An accessor is just a way to assign a piece of data to an attribute. We still need to do that mapping from data to visualization. For this we need a projector.
{code:java} renderer.project("x", getXDataValue, xScale);{code}
In the above line, renderer is the renderer we created above and it's calling the project function. Project needs parameters to tell it the attribute, how to get that attribute, and the scale to use. In this case, we want to assign a value for x. The code therefore reads that for each datapoint given to the renderer, assign x as the day value and use the xScale we defined previously.
# We need another accessor that will determine the y attribute. In this case we want the total commits for the y-axis, so our accessor looks like the following:
{code:java}
  function getYDataValue(d) {
    return d.total_commits;
  }
{code}
# Similarly, our projector looks like:
{code:java} renderer.project("y", getYDataValue, yScale);{code}
# Now that we have a map from the data to our linear chart, we can add in the rest of the code to build the chart. Notice it is the same as in the previous example. 
# Our final code looks like the following:
{code:java}
function makeCustomProjectorChart() {
  var xScale = new Plottable.Scale.Linear();
  var yScale = new Plottable.Scale.Linear();

  var xAxis = new Plottable.Axis.XAxis(xScale, "bottom");
  var yAxis = new Plottable.Axis.YAxis(yScale, "left");
  var renderer = new Plottable.Plot.Line(gitData, xScale, yScale);

  function getXDataValue(d) {
    return d.day;
  }
  renderer.project("x", getXDataValue, xScale);

  function getYDataValue(d) {
    return d.total_commits;
  }
  renderer.project("y", getYDataValue, yScale);

  var chart = new Plottable.Component.Table([
                    [yAxis, renderer],
                    [null,  xAxis   ]
                  ]);

  chart.renderTo("#customProjectorChart");
}
{code}
!customProj.png!

h2.Tutorial 3 - Flexible Layout
In the next example, we will create a chart with two subplots. Each plot will have a different y-axis that displays different information - total commits versus net commits - but both plots will share the same x-axis. The first subplot will use a Line renderer, and the second a Scatter renderer. Both plots will use the same data, which is why we can use the same x-axis for each subplot.

!tableSubplotConcept.png!

# First we need the html file. Notice that the data is the same as was used in the previous tutorial. 
{code:html}
<html>
  <head>
    <title>Plottable Tutorial 3: Layout</title>

    <link rel="stylesheet" type="text/css" href="http://palantir.github.io/plottable/plottable.css" />

    <script src="http://d3js.org/d3.v3.min.js" charset="utf-8"></script>
    <script src="http://palantir.github.io/plottable/plottable.js"></script>
    <script src="gitData.js"></script>
    <script src="subplots.js"></script>
  </head>
  <body>
    <svg id="chart" width="640" height="480"/>
  </body>
  <script> window.onload = makeChartWithSubplots; </script>
</html>
{code}
# Create a new JavaScript file called {{subplots.js}}. Since each subplot relies on the same x-axis, we start by creating the xScale and xAxis. 
{code:java}
function makeChartWithSubplots() {
  var xScale = new Plottable.Scale.Linear();
  var xAxis = new Plottable.Axis.XAxis(xScale, "bottom");
}
{code}
# Since we want two subplots, we need two y-axes and two y scales. The first subplot uses a Line renderer and the second a Scatter renderer. Notice that the same data and the same xScale are passed to each plot's renderer.
{code:java}
function makeChartWithSubplots() {
  var xScale = new Plottable.Scale.Linear();
  var xAxis = new Plottable.Axis.XAxis(xScale, "bottom");

  var lineYScale = new Plottable.Scale.Linear();
  var lineYAxis = new Plottable.Axis.YAxis(lineYScale, "left");
  var linePlot = new Plottable.Plot.Line(gitData, xScale, lineYScale);

  var circleYScale = new Plottable.Scale.Linear();
  var circleYAxis = new Plottable.Axis.YAxis(circleYScale, "left");
  var circlePlot = new Plottable.Plot.Scatter(gitData, xScale, circleYScale);
{code}
# As per the previous tutorial, we use projectors to choose the information to plot. The x-axis accessor is the same as in the previous tutorial because we again want days on the x-axis. 
{code:java}
  function getDayValue(d) {
    return d.day;
  }
  linePlot.project("x", getDayValue, xScale);
  circlePlot.project("x", getDayValue, xScale);
{code}
Both the linePlot and the circlePlot use the same x-axis, so both of their projectors use that same accessor. 
*DM: This isn't accurate, the fact that they use the same xAxis corresponds to that they have the same scale, but the fact that they are using the same accessor is a coincidence that they are displaying exactly the same data.*
# Next we need projectors for each y-axis. As in the previous example, the first y accessor returns total commits. 
{code:java}
  function getTotalCommits(d) {
    return d.total_commits;
  }
  linePlot.project("y", getTotalCommits, lineYScale);
{code}
Only the linePlot renderer needs access to the totalCommits data.
# For the second subplot, we want to display the commit size (i.e. the number of additions in the commit minus the deletions for a specific data point). 
{code:java}
  function getNetCommitSize(d) {
    return d.additions - d.deletions;
  }
  circlePlot.project("y", getNetCommitSize, circleYScale);
{code}
# The last thing we need is to put the pieces together - i.e add each subplot to a single chart. Unlike in the previous examples where the table only had two rows (one for the y-axis and renderer, and one for the x-axis), in this example we need a table with three rows - one for each y-axis and renderer, and one for the x-axis.
{code:java}
  var chart = new Plottable.Component.Table([
                    [lineYAxis,   linePlot],
                    [circleYAxis, circlePlot],
                    [null,        xAxis   ]
                  ]);
{code}
# Your final code should look like the following:
{code:java}
function makeChartWithSubplots() {
  var xScale = new Plottable.Scale.Linear();
  var xAxis = new Plottable.Axis.XAxis(xScale, "bottom");

  var lineYScale = new Plottable.Scale.Linear();
  var lineYAxis = new Plottable.Axis.YAxis(lineYScale, "left");
  var linePlot = new Plottable.Plot.Line(gitData, xScale, lineYScale);

  var circleYScale = new Plottable.Scale.Linear();
  var circleYAxis = new Plottable.Axis.YAxis(circleYScale, "left");
  var circlePlot = new Plottable.Plot.Scatter(gitData, xScale, circleYScale);

  function getDayValue(d) {
    return d.day;
  }
  linePlot.project("x", getDayValue, xScale);
  circlePlot.project("x", getDayValue, xScale);

  function getTotalCommits(d) {
    return d.total_commits;
  }
  linePlot.project("y", getTotalCommits, lineYScale);

  function getNetCommitSize(d) {
    return d.additions - d.deletions;
  }
  circlePlot.project("y", getNetCommitSize, circleYScale);

  var chart = new Plottable.Component.Table([
                    [lineYAxis,   linePlot],
                    [circleYAxis, circlePlot],
                    [null,        xAxis   ]
                  ]);

  chart.renderTo("#chart");
}
{code}
!subplot.png!

h2.Tutorial 4 - Labels and Nested Tables
The chart in Tutorial 3 accurately plots the data, but it lacks visual information that describes the data, such as axis labels. 
!tableNestedConcept.png!

# As in the previous tutorials, we start with html code:
{code:html}
<html>
  <head>
    <title>Plottable Tutorial 4: Advanced Layout and Labels</title>

    <link rel="stylesheet" type="text/css" href="http://palantir.github.io/plottable/plottable.css" />

    <script src="http://d3js.org/d3.v3.min.js" charset="utf-8"></script>
    <script src="http://palantir.github.io/plottable/plottable.js"></script>
    <script src="gitData.js"></script>
    <script src="labels.js"></script>
  </head>
  <body>
    <svg id="chart" width="640" height="480"/>
  </body>
  <script> window.onload = makeChartWithLabels; </script>
</html>
{code}
# The majority of the code in {{labels.js}} follows what we did in previous tutorials. We create axes, scales, renderers, and projectors before putting everything into a table to create the chart. The new piece for this example are nested tables, and use of the Label class. 
The Label constructor requires a string for the title, and a title's orientation. For example, if we want the x-axis label to say {{"Days"}} and to have a horizontal orientation (such that is it parallel to the x-axis), then the line of code is: 
{code:java}
var xAxisLabel = new Plottable.Component.Label("Days", "horizontal");
{code}
# For the y-axes labels, we follow the same principle, using "Commits" and "Net lines" as the titles, respectively, and a vertical orientation. Vertical-left indicates that the title is rotated counterclockwise, meaning it is oriented such that the bottom of the word is facing right. Vertical-right indicates the word is rotated clockwise. 
# The first part of labels.js should look like the following:
{code:java}
function makeChartWithLabels() {
  var xScale = new Plottable.Scale.Linear();
  var xAxis = new Plottable.Axis.XAxis(xScale, "bottom");
  var xAxisLabel = new Plottable.Component.Label("Days", "horizontal");

  var lineYScale = new Plottable.Scale.Linear();
  var lineYAxis = new Plottable.Axis.YAxis(lineYScale, "left");
  var commitsLabel = new Plottable.Component.Label("Commits", "vertical-left");
  var linePlot = new Plottable.Plot.Line(gitData, xScale, lineYScale);

  var circleYScale = new Plottable.Scale.Linear();
  var circleYAxis = new Plottable.Axis.YAxis(circleYScale, "left");
  var sizeLabel = new Plottable.Component.Label("Net Lines", "vertical-left");
  var circlePlot = new Plottable.Plot.Scatter(gitData, xScale, circleYScale);
{code}
# We can use the same two projectors as in the previous tutorial:
{code:java}
  function getDayValue(d) {
    return d.day;
  }
  linePlot.project("x", getDayValue, xScale);
  circlePlot.project("x", getDayValue, xScale);

  function getTotalCommits(d) {
    return d.total_commits;
  }
  linePlot.project("y", getTotalCommits, lineYScale);

  function getNetCommitSize(d) {
    return d.additions - d.deletions;
  }
  circlePlot.project("y", getNetCommitSize, circleYScale);
{code}
# Next we need to create the subtables to nest in the main table. We want a shared x-axis, so we need one table that displays the x-axis in one row and the x-axis label in the other. 
!titleX.png!
{code:java}
  var xAxisTable = new Plottable.Component.Table([
                          [xAxis],
                          [xAxisLabel]
                       ]);
{code}
# We also need to create tables for the two y-axes, such that the y-axis label is one column of the table and the other y-axis is in the other. We need two of these tables - one for each subplot.
!titleY.png!
{code:java}
  var commitsAxisTable = new Plottable.Component.Table([
                                [commitsLabel, lineYAxis]
                             ]);

  var netLinesAxisTable = new Plottable.Component.Table([
                                [sizeLabel, circleYAxis]
                             ]);
{code}
# Finally, we can embed the tables. In previous tutorials we created a table placing a y-axis in cell (0,0), a renderer in (0,1), another y-axis is (1,0), another renderer in (1,1), null in (2,0) and the x-axis in (2,1). Here, instead of placing the yAxis and xAxis objects in the table, we use the tables we just created. Meaning we put commitsAxisTable in (0,0), we still need the renderer to display, so we still put that in (0,1). Similarly, netLinesAxisTable goes in (1,0), and xAxisTable in (2,1).
{code:java}
  var chart = new Plottable.Component.Table([
                    [commitsAxisTable,   linePlot  ],
                    [netLinesAxisTable,  circlePlot],
                    [null,               xAxisTable    ]
                  ]);
{code}
We now have a table with three subtables. The main table displays the plots, while the subtables display the axes and labels. 
# Your final code should look like:
{code:java}
function makeChartWithLabels() {
  var xScale = new Plottable.Scale.Linear();
  var xAxis = new Plottable.Axis.XAxis(xScale, "bottom");
  var xAxisLabel = new Plottable.Component.Label("Days", "horizontal");

  var lineYScale = new Plottable.Scale.Linear();
  var lineYAxis = new Plottable.Axis.YAxis(lineYScale, "left");
  var commitsLabel = new Plottable.Component.Label("Commits", "vertical-left");
  var linePlot = new Plottable.Plot.Line(gitData, xScale, lineYScale);

  var circleYScale = new Plottable.Scale.Linear();
  var circleYAxis = new Plottable.Axis.YAxis(circleYScale, "left");
  var sizeLabel = new Plottable.Component.Label("Net Lines", "vertical-left");
  var circlePlot = new Plottable.Plot.Scatter(gitData, xScale, circleYScale);

  function getDayValue(d) {
    return d.day;
  }
  linePlot.project("x", getDayValue, xScale);
  circlePlot.project("x", getDayValue, xScale);

  function getTotalCommits(d) {
    return d.total_commits;
  }
  linePlot.project("y", getTotalCommits, lineYScale);

  function getNetCommitSize(d) {
    return d.additions - d.deletions;
  }
  circlePlot.project("y", getNetCommitSize, circleYScale);

  var xAxisTable = new Plottable.Component.Table([
                          [xAxis],
                          [xAxisLabel]
                       ]);

  var commitsAxisTable = new Plottable.Component.Table([
                                [commitsLabel, lineYAxis]
                             ]);

  var netLinesAxisTable = new Plottable.Component.Table([
                                [sizeLabel, circleYAxis]
                             ]);

  var chart = new Plottable.Component.Table([
                    [commitsAxisTable,   linePlot  ],
                    [netLinesAxisTable,  circlePlot],
                    [null,               xAxisTable    ]
                  ]);

  chart.renderTo("#chart");
}
{code}
!labelsNestedTables.png!






h2. Tutorial 5 - Bars
Creating bar charts and histograms are relatively similar to what we've done in previous tutorials. The main difference is the introduction of an Ordinal Scale instead of a Linear Scale. Additionally, we'll need a function that sets the rangeType (i.e. the range bounds for the bar) as either *bands* or *points* (concepts native to D3). 

Simply put, bands are used as the rangeType when you want to create bar charts; the width of the band is set by the scale (if you want to adjust the width of the bars, you need to set padding parameters in the function). In the diagram below, the bars are separated by a *step*. The step is a set size, the padding between the bars is set as a proportion of the step itself, and the bars take up the remaining length of the step.
You can also specify the distance to the left of the first bar and the right of the last bar.
!bands.png!

Points, on the other hand, is the rangeType used for histograms. When using Points, the width of the bar is based on pixels, and the space between is just what's left on the chart once you use the pixels for the bars. Bar A starts at point A  (unlike in bands where bar A was centered at point A). Points are currently the default RangeType for OrdinalScale().
!points.png!


The D3 documentation on each of these concepts is comprehensive and we recommend you look there before continuing:
* [Bands|https://github.com/mbostock/d3/wiki/Ordinal-Scales#ordinal_rangeBands]
* [Points|https://github.com/mbostock/d3/wiki/Ordinal-Scales#ordinal_rangePoints]




The following example will walk you through the creation of a bar chart. Here we are using a simple data set just to introduce the topic of bar charts:
{code}
var barData = [
  {category: "A", value: 2},
  {category: "B", value: 5},
  {category: "C", value: 8},
  {category: "D", value: -1},
  {category: "E", value: 3}
];
{code}

# As always, we start with the html code:
{code:html}
<html>
  <head>
    <title>Plottable Tutorial 5: Bar Chart</title>

    <link rel="stylesheet" type="text/css" href="http://palantir.github.io/plottable/plottable.css" />

    <script src="http://d3js.org/d3.v3.min.js" charset="utf-8"></script>
    <script src="http://palantir.github.io/plottable/plottable.js"></script>
    <script src="barData.js"></script>
    <script src="barChart.js"></script>
  </head>
  <body>
    <svg id="bar-chart" width="640" height="480"/>
  </body>
  <script> window.onload = makeBarChart; </script>
</html>
{code}
# The majority of the code in {{makeBarChart.js}} follows what we did in previous tutorials. We create axes, scales, renderers, and projectors before putting everything into a table to create the chart. The new pieces for this example are OrdinalScales and BarRenderer. 
# As always, we start by defining our scales. Here, since this is a vertical bar chart, we want the x scale to be ordinal, the y scale can remain linear.
{code:java}
function makeBarChart() {
  var xScale = new Plottable.Scale.Ordinal().rangeType("bands");
  var yScale = new Plottable.Scale.Linear();
{code}
Notice that we use the rangeType("bands") function for the range bounds because we are creating a bar chart.
# Next we create the axes and the renderer. The Bar renderer is very similar to the other renderers we have seen. However, this time we add an extra projector - one that sets the color (the fill) of the bars. The code to set the color is:
{code:java}
project("fill", function() { return "steelblue"; } );
{code}
# Finally, we put everything in a table to create the chart. This looks exactly the same as in previous examples.
# Your final code should look like the following:
{code:java}
function makeBarChart() {
  var xScale = new Plottable.Scale.Ordinal().rangeType("bands");
  var yScale = new Plottable.Scale.Linear();

  var xAxis = new Plottable.Axis.XAxis(xScale, "bottom", function(d) { return d; });
  var yAxis = new Plottable.Axis.YAxis(yScale, "left");
  var renderer = new Plottable.Plot.Bar(barData, xScale, yScale)
                              .project("x", "category", xScale)
                              .project("y", "value", yScale)
                              .project("fill", function() { return "steelblue"; } );

  var chart = new Plottable.Component.Table([
                    [yAxis, renderer],
                    [null,  xAxis   ]
                  ]);

  chart.renderTo("#bar-chart");
}
{code}
!barChart.png!

If instead of a vertical bar chart, we wish to display the bars horizontally, all we need to do is change the x and y scales, the projectors, and use HorizontalBar renderer:
{code:java}
function makeBarChart() {
  var xScale = new Plottable.Scale.Ordinal().rangeType("bands");
  var yScale = new Plottable.Scale.Linear();

  var xAxis = new Plottable.Axis.XAxis(xScale, "bottom");
  var yAxis = new Plottable.Axis.YAxis(yScale, "left");
  var renderer = new Plottable.HorizontalBar(barData, xScale, yScale)
                              .project("x", "value", xScale)
                              .project("y", "category", yScale)
                              .project("fill", function() { return "steelblue"; } );

  var chart = new Plottable.Table([
                    [yAxis, renderer],
                    [null,  xAxis   ]
                  ]);

  chart.renderTo("#bar-chart");
}
{code}
!horzBarChart.png!