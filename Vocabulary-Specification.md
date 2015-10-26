# map

**map** string string -> object

#### Definition

Takes in a projection type and a path for the map data and creates the basic map from them. All functions, unless otherwise stated, take 'map' or another function that acts on 'map' as a parameter. As such, it should typically be at the end of the expression.

#### Examples

[`map "albers" "./data/world.json"`](http://www.graffiticode.com/item?id=17327)

[`map "albers" "./data/world-50m.json"`](http://www.graffiticode.com/item?id=17329)

#### Projection Options
* albers
* azimuthal equal area
* azimuthal equidistant
* conic conformal
* conic equal area
* conic equidistant
* equirectangular
* gnomonic
* mercator
* transverse mercator
* orthographic
* stereographic

#### Map Options
* ./data/world.json (all states and provinces)
* ./data/world-50m.json (countries only)

#### Errors

1. _Argument projection is not a valid type._
2. _Argument map is not a valid string._

#### Tests

- [x] Test all projection options
- [x] Test all map options
- [x] Test with invalid projection option

---

# get

**get** string -> object

#### Definition

Takes in a URL and parses it to provide a map for the map function to take in.

#### Examples

#### Errors

1. _Argument is not a valid URL._

---

# width

**width** number object -> object

#### Definition

Takes in a positive number and sets the width of the map specified. This does not alter the scale of the graph itself, only the size of the box it's in. If not specified, this defaults to the window width.

#### Examples

[`width 500 map "albers" "./data/world-50m.json"`](http://www.graffiticode.com/item?id=17330)

`width "-30" map "albers" "./data/world-50m.json"`
> ERROR _Argument must be a positive number._

#### Errors

1. _Argument Map invalid._
2. _Argument must be a positive number._

#### Tests

- [x] Test range of widths
- [x] width 0
- [x] width 5000
- [x] width -50

---

# position

**position** number number object -> object

#### Definition

Takes in a latitude and longitude and sets the centering of the map specified.

#### Examples

[`position 0 60 map "albers" "./data/world-50m.json"`](http://www.graffiticode.com/item?id=17333)

#### Errors

1. _Argument Map invalid._
2. _Argument latitude is not a number._
3. _Argument longitude is not a number._

#### Tests

- [x] Test range of latitudes
- [x] position 0 0
- [x] position 60 0
- [x] position -60 0
- [x] position 150 0
- [x] position -150 0
- [x] Test range of longitudes
- [x] position 0 100
- [x] position 0 200
- [x] position 0 -100
- [x] position 0 -200

---

# height

**height** number object -> object

#### Definition

Takes in a positive number and sets the height of the map specified. This does not alter the scale of the graph itself, only the size of the box it's in. If not specified, this defaults to the window height.

#### Examples

[`height 700 map "albers" "./data/world-50m.json"`](http://www.graffiticode.com/item?id=17331)

#### Errors

1. _Argument Map invalid._
2. _Argument must be a positive number._

#### Tests

- [x] Test range of heights
- [x] height 0
- [x] height 5000
- [x] height -50

---

# scale

**scale** number object -> object

#### Definition

Takes in a positive number and sets the scale of the map specified. The smaller the scale, the more 'zoomed in' the map is.

#### Examples

[`scale 100 map "albers" "./data/world-50m.json"`](http://www.graffiticode.com/item?id=17332)

#### Errors

1. _Argument Map invalid._
2. _Argument must be a positive number._

#### Tests

- [x] Test range of scales
- [x] scale 0
- [x] scale 5000
- [x] scale -50

---

# parallels

**parallels** number number object -> object

#### Definition

Takes in a latitude and longitude for the parallels of the graph specified.

#### Examples

[`parallels "29.5" "60.5" map "albers" "./data/world-50m.json"`](http://www.graffiticode.com/item?id=17334)

#### Errors

1. _Argument Map invalid._
2. _Argument latitude is not a number._
3. _Argument longitude is not a number._

#### Tests

- [x] Test range of latitudes
- [x] parallels 0 0
- [x] parallels 60 0
- [x] parallels -60 0
- [x] parallels 150 0
- [x] parallels -150 0
- [x] Test range of longitudes
- [x] parallels 0 100
- [x] parallels 0 200
- [x] parallels 0 -100
- [x] parallels 0 -200

---

# rotate

**rotate** list[number] object -> object

#### Definition

Takes in a value for yaw, pitch, and roll, and rotates the globe the map projection acts on accordingly. All values are given in degrees. Roll is an optional value, and will default to zero.

#### Examples

[`rotate [180, 0] map "albers" "./data/world-50m.json"`](http://www.graffiticode.com/item?id=17335)

[`rotate [0, 90] map "albers" "./data/world-50m.json"`](http://www.graffiticode.com/item?id=17336)

[`rotate [0, 0, 180] map "albers" "./data/world-50m.json"`](http://www.graffiticode.com/item?id=17337)

#### Errors

1. _Argument Map invalid._
2. _Argument yaw is not a number._
3. _Argument pitch is not a number._
4. _Argument must be an array with at least two values._

#### Tests

- [x] Test range of yaw
- [x] rotate [0 0]
- [x] rotate [60 0]
- [x] rotate [-60 0]
- [x] rotate [150 0]
- [x] rotate [-150 0]
- [x] rotate [380 0]
- [x] rotate [-380 0]
- [x] Test range of pitch
- [x] rotate [0 60]
- [x] rotate [0 -60]
- [x] rotate [0 150]
- [x] rotate [0 -150]
- [x] rotate [0 380]
- [x] rotate [0 -380]

---

# limit

**limit** list[number] list[number] object -> object

#### Definition

Takes in a minimum and maximum latitude and longitude for the map specified and only draws areas that are at least partially in the selected area. This is primarily to reduce the amount being drawn when only a portion of the world map concerns the user.

#### Examples

[`limit ["25", 50] ["-130", "-70"] map "albers" "./data/world-50m.json"`](http://www.graffiticode.com/item?id=17338)

#### Errors

1. _Argument Map invalid._
2. _Argument latitude is not a number._
3. _Argument longitude is not a number._

---

# zoom

**zoom** number number object -> object

#### Definition

Takes in a minimum and maximum zoom distance for the map specified and enables the user to pan the map and zoom within the designated limitations using the mouse.

#### Examples

[`zoom 1 10 map "albers" "./data/world-50m.json"`](http://www.graffiticode.com/item?id=17339)

#### Errors

1. _Argument Map invalid._
2. _Argument max is not a positive number._
3. _Argument min is not a positive number._
4. _Argument min is larger than max._

#### Test

- [x] Test range of scales
- [x] zoom 0 1
- [x] zoom 1 1
- [x] zoom 0 0
- [x] zoom 10 1
- [x] zoom 1 10
- [x] zoom 1 100
- [x] zoom "0.001" 1
- [x] zoom 10 100

---

# title

**title** string string object -> object

#### Definition

Takes in an arbitrary string and a string designating position ('top left', 'bottom middle', etc) and provides title text for the graph.

#### Examples

[`title "World Map" "top middle" map "albers" "./data/world-50m.json"`](http://www.graffiticode.com/item?id=17360)

#### Errors

1. _Argument Map invalid._
2. _Argument position is not a valid string._
3. _Argument title cannot be an object._

#### Test

- [x] Test all positions
- [x] Test non-string
- [x] Test empty string

---

# rgb

**rgb** number number number -> object

#### Definition

Takes in three positive numbers below 255, and outputs a color to be used by the color specification functions. This does not require a specified map, and is typically passed in as a parameter to the aforementioned functions.

#### Examples

`rgb 255 0 0`
> `{ "r": 255, "g": 0, "b": 0 }`

#### Errors

1. _Argument must be between 0 and 255._

#### Tests

- [x] Test range of colors
- [x] rgb 0 0 0
- [x] rgb 255 0 0
- [x] rgb 0 255 0
- [x] rgb 0 0 255
- [x] rgb 300 0 0
- [x] rgb 0 300 0
- [x] rgb 0 0 300
- [x] rgb -100 0 0
- [x] rgb 0 -100 0
- [x] rgb 0 0 -100

---

# rgba

**rgba** number number number number -> object

#### Definition

Takes in four positive numbers, the first three below 255, and outputs a color and opacity to be used by the color specification functions. This does not require a specified map, and is typically passed in as a parameter to the aforementioned functions.

#### Examples

`rgba 255 0 0 50`
> `{ "r": 255, "g": 0, "b": 0, "a": 0.5 }`

#### Errors

1. _Argument must be between 0 and 255._
2. _Alpha must be a positive number._

#### Tests

- [x] Test range of colors
- [x] rgba 0 0 0 0
- [x] rgba 0 0 0 "0.5"
- [x] rgba 0 0 0 1
- [x] rgba 0 0 0 50
- [x] rgba 0 0 0 100
- [x] rgba 255 0 0 1
- [x] rgba 0 255 0 1
- [x] rgba 0 0 255 1
- [x] rgba 300 0 0 1
- [x] rgba 0 300 0 1
- [x] rgba 0 0 300 1
- [x] rgba -100 0 0 1
- [x] rgba 0 -100 0 1
- [x] rgba 0 0 -100 1

---

# brewer

**brewer** string object -> list[string]

#### Definition

A string specifying a brewer palette and outputs a list of colors to be used by the color specification functions. The terminology takes a color or set of colors, such as "yellow green" or "orange red". This does not require a specified map, and is typically passed in as a parameter to the aforementioned functions.

#### Examples

`brewer "green"`
> `["#edf8e9","#bae4b3","#74c476","#238b45",...]`

### Brewer Color Options
* yellow green
* yellow green blue
* green blue
* blue green
* purple blue green
* purple blue
* blue purple
* red purple
* purple red
* orange red
* yellow orange red
* yellow orange brown
* purple
* blue
* green
* orange
* red
* grey
* purple orange
* brown bluegreen
* purple green
* pink yellowgreen
* red blue
* red grey
* red yellow blue
* red yellow green
* spectral
* dark
* pastel
* accent

#### Errors

1. _Unrecognized color._

#### Tests

- [x] Test all color options

---

# fill

**fill** list[object] | list[string] object -> object

#### Definition

Takes in a list of colors and sets the colors of the specified map.

#### Examples

[`fill [rgb 255 0 0] map "albers" "./data/world-50m.json"`](http://www.graffiticode.com/item?id=17340)

[`fill [rgba 255 0 0 50] map "albers" "./data/world-50m.json"`](http://www.graffiticode.com/item?id=17341)

[`fill brewer "orange" map "albers" "./data/world-50m.json"`](http://www.graffiticode.com/item?id=17342)

#### Errors

1. _Argument Map invalid._
2. _Please provide a valid color._
3. _Please provide a valid color at index %i._

#### Tests

- [x] fill with correct rgb color
- [x] fill with correct rgba color
- [x] fill with correct brewer color
- [x] fill with correct rgb color array
- [x] fill with correct rgba color array
- [x] fill with correct mixed color array
- [x] fill with incorrect versions of the above
- [x] fill with mixed versions of the above

---

# highlight

**highlight** list[number, object] object -> object

#### Definition

Takes in a list of ID-color pairs and changes the colors of the specific locations designated on the map.

#### Examples

[`highlight [[840, rgb 255 0 0], [124, rgb 200 0 0], [484, rgb 150 0 0]] map "albers" "./data/world-50m.json"`](http://www.graffiticode.com/item?id=17357)

#### Errors

1. _Argument Map invalid._
2. _Argument colors must be an array._
3. _Argument ids must be an array._
4. _Index %i contains an invalid id._
5. _Please provide a valid color at index %i._

#### Tests

- [x] perform the same tests as fill on color
- [x] test non-numeric ids
- [x] test valid id
- [x] test multiple valid ids

---

# click-highlight

**click-highlight** list[number, object] object -> object

#### Definition

Takes in a list of ID-color pairs and changes the colors of the specific locations designated on the map when clicked. Setting the ID of zero sets the default for all locations when clicked.

#### Examples

[`click-highlight [[0, rgb 0 255 0], [840, rgb 255 0 0], [124, rgb 200 0 0], [484, rgb 150 0 0]] map "albers" "./data/world-50m.json"`](http://www.graffiticode.com/item?id=17358)

#### Errors

1. _Argument Map invalid._
2. _Argument colors must be an array._
3. _Argument ids must be an array._
4. _Index %i contains an invalid id._
5. _Please provide a valid color at index %i._

#### Tests

- [x] perform the same tests as highlight
- [x] test functionality with id of 0

---

# border-color

**border-color** object | string object -> object

#### Definition

Takes in a color and sets the color of the borders of the specified map.

#### Examples

[`border-color rgb 255 0 0 map "albers" "./data/world-50m.json"`](http://www.graffiticode.com/item?id=17344)

[`border-color rgba 255 0 0 50 map "albers" "./data/world-50m.json"`](http://www.graffiticode.com/item?id=17345)

#### Errors

1. _Argument Map invalid._
2. _Please provide a valid color._

#### Tests

- [x] fill with correct rgb color
- [x] fill with correct rgba color
- [x] fill with incorrect input

---

# background

**background** object | string object -> object

#### Definition

Takes in a color and sets the color of the background of the specified map.

#### Examples

[`background rgb 100 100 100 map "albers" "./data/world-50m.json"`](http://www.graffiticode.com/item?id=17346)

#### Errors

1. _Argument Map invalid._
2. _Please provide a valid color._

#### Tests

- [x] fill with correct rgb color
- [x] fill with correct rgba color
- [x] fill with incorrect input

---

# fill-opacity

**fill-opacity** object | string object -> object

#### Definition

Takes in a positive number and sets the opacity of the specified map. This does not override the opacity of colors with a specified alpha, but sets the opacity of all the colors that do not have it.

#### Examples

[`fill-opacity 70 map "albers" "./data/world-50m.json"`](http://www.graffiticode.com/item?id=17347)

[`fill-opacity 25 map "albers" "./data/world-50m.json"`](http://www.graffiticode.com/item?id=17348)

#### Errors

1. _Argument Map invalid._
2. _Alpha must be a positive number._

#### Tests

- [x] fill-opacity 0
- [x] fill-opacity -1
- [x] fill-opacity '0.5'
- [x] fill-opacity 50
- [x] fill-opacity 1
- [x] fill-opacity 1000

---

# features

**features** list[object] object -> object

#### Definition

Takes in a list of functions that output graph features, such as points or lines on the graph (functions specified below), and appends them to the given map.

#### Errors

1. _Argument Map invalid._
2. _Index %i contains an invalid feature._
3. _Argument features must be an array._

#### Tests

- [x] Test with single valid feature
- [x] Test with multiple valid features
- [x] Test with single invalid feature
- [x] Test with multiple invalid features
- [x] Test with some valid and some invalid features

---

# point

**point** number number object -> object

#### Definition

Takes in a latitude and a longitude, and generates a point object to be used by the 'features' function.

#### Examples

[`features [point "38" "-77"] map "albers" "./data/world-50m.json"`](http://www.graffiticode.com/item?id=17349)

#### Errors

1. _Argument for latitude invalid._
2. _Argument for longitude invalid._

#### Tests

- [x] Test range of latitudes
- [x] point 0 0
- [x] point 60 0
- [x] point -60 0
- [x] point 150 0
- [x] point -150 0
- [x] Test range of longitudes
- [x] point 0 100
- [x] point 0 200
- [x] point 0 -100
- [x] point 0 -200

---

# path

**path** list[object] object -> object

#### Definition

Takes in a list of points, and generates a path object to be used by the 'features' function. This path uses great arcs between the given points and also draws the points themselves.

#### Examples

[`features [path [point 38 "-77", point 55 67]] map "albers" "./data/world-50m.json"`](http://www.graffiticode.com/item?id=17350)

#### Errors

1. _Argument is not a valid array._
2. _Index %i contains an invalid point._

#### Tests

- [x] combine point tests

---

# color

**color** object | string object -> object

#### Definition

Takes in a color and a point or path and sets the object's color.

#### Examples

[`features [color rgb 0 255 0 point "38" "-77"] map "albers" "./data/world-50m.json"`](http://www.graffiticode.com/item?id=17351)

[`features [color rgb 0 255 0 path [point 38 "-77", point 55 67]] map "albers" "./data/world-50m.json"`](http://www.graffiticode.com/item?id=17354)

#### Errors

1. _Argument is not a point or path._
2. _Please provide a valid color._

#### Tests

- [x] correct rgb color
- [x] correct rgba color
- [x] incorrect input

---

# size

**size** number object -> object

#### Definition

Takes in a positive number and a point or path and alters the point's size or path's thickness.

#### Examples

[`features [size 10 point "38" "-77"] map "albers" "./data/world-50m.json"`](http://www.graffiticode.com/item?id=17352)

[`features [size 5 path [point 38 "-77", point 55 67]] map "albers" "./data/world-50m.json"`](http://www.graffiticode.com/item?id=17355)

#### Errors

1. _Argument is not a point or path._
2. _Argument is not a positive number._

#### Tests

- [x] Test range of sizes
- [x] size 0
- [x] size 50
- [x] size -50

---

# label

**label** string object -> object

#### Definition

Takes in a string and a point and adds a label under the point.

#### Examples

[`features [label "Washington" point "38" "-77"] fill rgb 100 100 100 map "albers" "./data/world-50m.json"`](http://www.graffiticode.com/item?id=17353)

#### Errors

1. _Argument is not a point._
2. _Argument is not a valid string or number._

#### Tests

- [x] Test with valid string label
- [x] Test with non-string label
- [x] Test with empty string

---