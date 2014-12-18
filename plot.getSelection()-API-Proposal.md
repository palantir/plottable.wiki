Plottable was meant to be a wrapper around D3 that would allow for plotting without needing to deal with the grit of D3 (Selections, Pixel Placement, etc.).  As a result, there was a philosophy surrounding never wanting to expose pure D3 to the user so that they can focus on using Plottable with only Plottable semantics.

However, as time went on, we have found that this restricts the user if they wanted to interact with the plot using their knowledge of D3 (Custom handlers on interactions).  Also, for developers we have not exposed such high-convenience functions often (the only one that comes to mind is the highly-convenient getBars function on bar plots).

We want to steer in the direction of getBars so that creating interaction logic within the codebase and from the user perspective gets significantly easier.

Below is a list of API endpoints that we may want to expose.