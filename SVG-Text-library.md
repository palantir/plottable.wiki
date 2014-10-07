This page is dedicated for upcoming library for text manipulation on SVG - texvig.js. 

# API:
* `TextWriter` - measurer and writer for specific `d3.selection`
  * dynamic `textDirection`
  * dynamic `maxLines`
  * dynamic `measureType` - `measureByCharacter/measureByEntireString`
  * dynamic way of handling whitespaces - `withoutChange/asOneSpace`
  * dynamic `useCache`

# Feature requests:
* multi-line wrapping text with ellipsis
* multi-local support (bi-directional)
* accepting different than `<text>` nodes
* provide an endpoint to measure text without specifying any `d3.selection` - one measurer across whole library

# Dependencies:
* d3.js 