Features with location attributes can be described by a set of geographic information. When transferring data about physical farm features, the following Geographic Coordinates, Geographic Shape, and Feature Identifier SHOULD be interchanged with that data. Geographic coordinates and shape are applicable for each location feature so will not be replicated throughout the document.

##Attributes and Data Types
Geographic Coordinates	Coordinates representing a location, using latitude and longitude, or a recognised coordinate system identified using the European Petroleum Survey Group (EPSG) [parameter registry guide](http://www.iogp.org/pubs/373-07-3.pdf).

* **Geographic Shape**: OGC Web Feature Service URL or string of embedded feature, using a recognised coordinate system identified using the European Petroleum Survey Group (EPSG) [parameter registry guide](http://www.iogp.org/pubs/373-07-3.pdf).
* **Feature Identifier** _String_: Identifier used to identify the feature
* **Feature Name** _String_: Name used to identify the feature
* **validFrom** _ISO Date_: Date at which this spatial data object begins
* **validThrough** _ISO Date_: Date at which this spatial data object ends
