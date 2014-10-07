This page is dedicated for upcoming library for text manipulation on SVG - texvig.js. 

# API:
* `TextMeasurerBuilder` - singleton, which is responsible for generating measurer for specific selection
  * `getTextMeasurer(selection: d3.selection)`
* `TextMeasurer` - measurer for specific `d3.selection`
  * dynamic `textDirection`
  * dynamic `maxLines`

# Feature requests:
* multi-line wrapping text with ellipsis
* multi-local support (bi-directional)
* accepting different than `<text>` nodes
* provide an endpoint to measure text without specifying any `d3.selection` - one measurer across whole library

# Dependencies:
* d3.js 