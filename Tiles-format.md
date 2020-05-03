Tiles for Kothic JS can be generated from osm2pgsql PostGIS database by a script like [json_getter.py](https://github.com/kothic/kothic/blob/master/src/json_getter.py)

See [[json_getter-setup]] for an setup howto.

An example set of tiles is hosted on http://osmosnimki.ru/vtile/ - please don't use it heavily-loaded projects for now.

Tile names follow OSM scheme: tile /0/0/0.js contains whole world, tile /1/0/0.js contains left-upper corner of tile /0/0/0.js and so on (more info: [Slippy map tilenames](http://wiki.openstreetmap.org/wiki/Slippy_map_tilenames))

As of May 2020 (post-Leaflet 1.x compatibility), tiles are GeoJSON-like (but without a 'geometry' property, and using Spherical Mercator as described below) and should follow this scheme:
{"features":[ _features list_ ], "bbox":[ _EPSG:4326 bounding box_ ], "granularity": _granularity_ }

All coordinates of features should be Spherical Mercator integers. To save bandwidth and disk space, they are calculated to be relative to tile boundaries: [0,0] represents lower right corner, and [_granularity_, _granularity_] represents upper right.

**Features list** contains features as JSON objects one by one, and are alike [usual GeoJSON](http://geojson.org/geojson-spec.html#appendix-a-geometry-examples). 

{"reprpoint":[5388,5976],"type":"Polygon","properties":{"landuse":"residential","name":"гостинный двор"},"coordinates":\[\[\[5380,5975],[5383,5985],[5397,5979],[5391,5968],[5380,5975]]]}

Polygons have additional field "reprpoint", which stores coordinates of "representative point" that lies inside the source polygon - a point where an icon or text should be drawn. That point can be even outside of the tile.

If a polygon or a line crosses a tile boundary, it should be cropped to only contain points that lie inside or on boundary of a tile, but Kothic JS will automatically hide edges of polygon which lie on tile boundaries.
