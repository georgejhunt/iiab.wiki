#### What Tools, Formats To Use
* Explore OSM as a Data Source (National Geographics looks encumbered)
* Mapbox created MBTiles sqlite format, but then acted proprietary about it -- see https://github.com/osm2vectortiles/osm2vectortiles#osm2vectortiles and an issue thread at https://github.com/osm2vectortiles/osm2vectortiles/issues/387 -- which makes https://github.com/openmaptiles/openmaptiles look more attractive.

#### Sources:
* Subsets of OSM data in .pbf openstreetmap format updated weekly -- http://download.geofabrik.de/index.html
* Regional subsets of OSM data in MVT .mbtiles format -- https://openmaptiles.com/downloads/planet/
* Format for mbtiles -- open spec https://github.com/mapbox/mbtiles-spec
* Ocean depth vectors available at http://www.naturalearthdata.com/downloads/
#### Transforms:
* Docker and tutorials for generating mbtiles from .pbf subsets -- https://github.com/openmaptiles/openmaptiles
* Edit styles with maputnik https://github.com/maputnik/editor/
* Merge shape files with low level tool ogr2ogr -- https://www.northrivergeographic.com/ogr2ogr-merge-shapefiles

#### Servers:
* A php apache server serves mbtiles (multiple) to client -- https://github.com/klokantech/tileserver-php

#### Clients:
* Open source javascript client -- https://openlayers.org/ (tutorial useful at https://openlayers.org/workshop/en/)
* Quandary about typeahead. The current bootstrap works with twitter/typeahead, which in turn requires bloodhound, which adds more complexity than I think is necessary.  But if I use an older typeahead, that worked with bootstrapo versin 2, the maintenance and documentation will become an issue. See https://github.com/twitter/typeahead.js/blob/master/README.md