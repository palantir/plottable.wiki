This page is dedicated for upcoming library for text manipulation on SVG - texvig.js. 

# API:
* `TextWriter` - writer for specific `d3.selection`
  * dynamic `textDirection`
  * dynamic `maxLines`
* `TextMeasurer` - measurer for specific `d3.selection` or general one
  * dynamic `measureType` - `measureByCharacter/measureByEntireString`
  * dynamic way of handling whitespaces - `withoutChange/asOneSpace`
  * `applyCssClass(cl: string)` - applying specific css class for corresponding `d3.selection`
  * `removeCssClass(cl: string)` - removing if exists specific css class from `d3.selection`
  * `calculateDimension(text: string): Dimensions
* `CacheTextMeasurer extends TextMeasurer` 
  * cache dimension of each character

# Feature requests:
* multi-line wrapping text with ellipsis
* multi-local support (bi-directional)
* accepting different than `<text>` nodes
* provide an endpoint to measure text without specifying any `d3.selection` - one measurer across whole library

# Dependencies:
* d3.js 

Following [bugs](https://github.com/palantir/plottable/labels/Text) needs to be resolved with library.