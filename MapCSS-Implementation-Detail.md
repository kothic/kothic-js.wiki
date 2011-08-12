Since MapCSS specification is still under development, we provide exact list of MapCSS features available in Kothic-JS renderer. All features of MapCSS 0.2 can be parsed by MapCSS parser, but some wasn't implemented yet.  

# Selectors
## Type
node, way, line, area

## Zoom
Mapnik-style zoom levels (z1-18)

## Pseudeo-classes
 
# Properties
## Common
z-index
-x-mapnik-layer
## Line

width, color, opacity, dashes, linecap, linejoin
casing-width, casing-color, casing-opacity, casing-dashes, casing-linecap, casing-linejoin
line-symbolizer

## Polygon
fill, fill-color, fill-opacity, fill-image

## Text
## Icon
## Classes

# Eval expressions
Eval expressions syntax was implemented according to [Eval Syntax Specification](http://wiki.openstreetmap.org/wiki/MapCSS/0.2/eval). All built-in functions are supported: **tag**, **prop**, **cond**, **any**, **max**, **min**, **int**, **num**, **metric**, **zmetric**, **sqrt**.