# map

**map** string number number -> object

#### Definition

Takes in a projection type, a latitude, and a longitude, and creates the basic map from them. All functions, unless otherwise stated, take 'map' or another function that acts on 'map' as a parameter. As such, it should typically be at the end of the expression.

#### Examples

[`map "albers" 60 0`](http://www.graffiticode.com/item?id=16156)

### Projection Options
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

#### Errors

1. _Argument projection is not a valid type._
2. _Argument latitude is not a number._
3. _Argument longitude is not a number._

---

# width

**width** number object -> object

#### Definition

Takes in a positive number and sets the width of the map specified. This does not alter the scale of the graph itself, only the size of the box it's in.

#### Examples

[`width 500 map "albers" 60 0`](http://www.graffiticode.com/item?id=16157)

`width "-30" map "albers" 60 0`
> ERROR _Argument must be a positive number._

#### Errors

1. _Argument Map invalid._
2. _Argument must be a positive number._

---

# height

**height** number object -> object

#### Definition

Takes in a positive number and sets the height of the map specified. This does not alter the scale of the graph itself, only the size of the box it's in.

#### Examples

[`height 700 map "albers" 60 0`](http://www.graffiticode.com/item?id=16158)

#### Errors

1. _Argument Map invalid._
2. _Argument must be a positive number._

---

# scale

**scale** number object -> object

#### Definition

Takes in a positive number and sets the scale of the map specified. The smaller the scale, the more 'zoomed in' the map is.

#### Examples

[`scale 100 map "albers" 60 0`](http://www.graffiticode.com/item?id=16159)

#### Errors

1. _Argument Map invalid._
2. _Argument must be a positive number._

---

# parallels

**parallels** number number object -> object

#### Definition

Takes in a latitude and longitude for the parallels of the graph specified.

#### Examples

[`parallels "29.5" "60.5" map "albers" 60 0`](http://www.graffiticode.com/item?id=16160)

#### Errors

1. _Argument Map invalid._
2. _Argument latitude is not a number._
3. _Argument longitude is not a number._

---

# rotate

**rotate** list[number] object -> object

#### Definition

Takes in a value for yaw, pitch, and roll, and rotates the globe the map projection acts on accordingly. All values are given in degrees. Roll is an optional value, and will default to zero.

#### Examples

[`rotate [180, 0] map "albers" 60 0`](http://www.graffiticode.com/item?id=17108)

[`rotate [0, 90] map "albers" 60 0`](http://www.graffiticode.com/item?id=17111)

[`rotate [0, 0, 180] map "albers" 60 0`](http://www.graffiticode.com/item?id=17113)

#### Errors

1. _Argument Map invalid._
2. _Argument yaw is not a number._
3. _Argument pitch is not a number._
4. _Argument must be an array with at least two values._

---

# limit

**limit** list[number] list[number] object -> object

#### Definition

Takes in a minimum and maximum latitude and longitude for the map specified and only draws areas that are at least partially in the selected area. This is primarily to reduce the amount being drawn when only a portion of the world map concerns the user.

#### Examples

[`limit ["25", 50] ["-130", "-70"] map "albers" 60 0`](http://www.graffiticode.com/item?id=16163)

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

[`zoom 1 10 map "albers" 60 0`](http://www.graffiticode.com/item?id=16267)

#### Errors

1. _Argument Map invalid._
2. _Argument max is not a positive number._
3. _Argument min is not a positive number._
4. _Argument min is larger than max._

---

# states

**states** object -> object

#### Definition

Sets the specified map to fill in by state and province instead of country. This gives substantially more detail but takes longer to draw at the world level.

#### Examples

[`states map "albers" 60 0`](http://www.graffiticode.com/item?id=16164)

#### Errors

1. _Argument Map invalid._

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

---

# fill

**fill** list[object] | list[string] object -> object

#### Definition

Takes in a list of colors and sets the colors of the specified map.

#### Examples

[`fill [rgb 255 0 0] map "albers" 60 0`](http://www.graffiticode.com/item?id=16165)

[`fill [rgba 255 0 0 50] map "albers" 60 0`](http://www.graffiticode.com/item?id=16166)

[`fill brewer "orange" map "albers" 60 0`](http://www.graffiticode.com/item?id=16167)

#### Errors

1. _Argument Map invalid._
2. _Please provide a valid color._
3. _Please provide a valid color at index %i._

---

# highlight

**highlight** list[number] list[object] | list[string] object -> object

#### Definition

Takes in a list of IDs and a list of colors and changes the colors of the specific locations designated on the map.

#### Examples

[`highlight [840, 124, 484] [rgb 255 0 0, rgb 200 0 0, rgb 150 0 0] map "albers" 60 0`](http://www.graffiticode.com/item?id=17242)

#### Errors

1. _Argument Map invalid._
2. _Argument colors must be an array._
3. _Argument ids must be an array._
4. _Index %i contains an invalid id._
5. _Please provide a valid color at index %i._

---

# border-color

**border-color** object | string object -> object

#### Definition

Takes in a color and sets the color of the borders of the specified map.

#### Examples

[`border-color rgb 255 0 0 map "albers" 60 0`](http://www.graffiticode.com/item?id=16168)

[`border-color rgba 255 0 0 50 map "albers" 60 0`](http://www.graffiticode.com/item?id=16169)

#### Errors

1. _Argument Map invalid._
2. _Please provide a valid color._

---

# background

**background** object | string object -> object

#### Definition

Takes in a color and sets the color of the background of the specified map.

#### Examples

[`background rgb 100 100 100 map "albers" 60 0`](http://www.graffiticode.com/item?id=16173)

#### Errors

1. _Argument Map invalid._
2. _Please provide a valid color._

---

# fill-opacity

**fill-opacity** object | string object -> object

#### Definition

Takes in a positive number and sets the opacity of the specified map. This does not override the opacity of colors with a specified alpha, but sets the opacity of all the colors that do not have it.

#### Examples

[`fill-opacity 70 map "albers" 60 0`](http://www.graffiticode.com/item?id=16174)

[`fill-opacity 25 map "albers" 60 0`](http://www.graffiticode.com/item?id=16175)

#### Errors

1. _Argument Map invalid._
2. _Alpha must be a positive number._

---

# features

**features** list[object] object -> object

#### Definition

Takes in a list of functions that output graph features, such as points or lines on the graph (functions specified below), and appends them to the given map.

#### Errors

1. _Argument Map invalid._
2. _Index %i contains an invalid feature._
3. _Argument features must be an array._

---

# point

**point** number number object -> object

#### Definition

Takes in a latitude and a longitude, and generates a point object to be used by the 'features' function.

#### Examples

[`features [point "38" "-77"] map "albers" 60 0`](http://www.graffiticode.com/item?id=16459)

#### Errors

1. _Argument for latitude invalid._
2. _Argument for longitude invalid._

---

# path

**path** list[object] object -> object

#### Definition

Takes in a list of points, and generates a path object to be used by the 'features' function. This path uses great arcs between the given points and also draws the points themselves.

#### Examples

[`features [path [point 38 "-77", point 55 67]] map "albers" 60 0`](http://www.graffiticode.com/item?id=16997)

#### Errors

1. _Argument is not a valid array._
2. _Index %i contains an invalid point._

---

# color

**color** object | string object -> object

#### Definition

Takes in a color and a point or path and sets the object's color.

#### Examples

[`features [color rgb 0 255 0 point "38" "-77"] map "albers" 60 0`](http://www.graffiticode.com/item?id=16460)

#### Errors

1. _Argument is not a point or path._
2. _Please provide a valid color._

---

# size

**size** number object -> object

#### Definition

Takes in a positive number and a point or path and alters the point's size or path's thickness.

#### Examples

[`features [size 10 point "38" "-77"] map "albers" 60 0`](http://www.graffiticode.com/item?id=16461)

#### Errors

1. _Argument is not a point or path._
2. _Argument is not a positive number._

---

# label

**label** string object -> object

#### Definition

Takes in a string and a point and adds a label under the point.

#### Examples

[`features [label "Washington" point "38" "-77"] fill rgb 100 100 100 map "albers" 60 0`](http://www.graffiticode.com/item?id=17008)

#### Errors

1. _Argument is not a point._

---