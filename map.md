## What is a Map?


Atlas use Leaflet library for handling maps (see Leaflet documentation http://leafletjs.com/ for better understanding how Atlas deals with maps).
In simple words a map is a collection of an unprecised number of layers. Every layers can be one of the following types:
- Tiles layer. Represents the base visual informations of the map, moreover it carries informations on the calibration of the maps and how to compute volumes.
- Image layer. Represents an image overlay, rarely used.
- Points layer. Represents a collection of points, Atlas is able to compute the number of those points in any given regions.
- Pixels layer. Represents information pixel-wise, useful for representing density maps or holes maps.
- Guide layer. Represents a grid of points that are used to guide in the drawing of regions.
- Drawn polygons. Collections of drawn regions.
- Polygons. Collection of regions, with respect to Drawn polygons the difference is that the polygons added in this way to the map can not be edited by the user.


### File format

The map are read, saved and stored using Javascript object notations, in particular are stored in JSON format that is a plain text file with `name : value` fields (see http://json.org/).


### Layer types

#### Tiles layer
