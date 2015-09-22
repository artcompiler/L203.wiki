# map

**map** string number number -> object

#### Definition

Takes in a projection type, a latitude, and a longitude, and creates the basic map from them. All functions, unless otherwise stated, take 'map' or another function that acts on 'map' as a parameter. As such, it should typically be at the end of the expression.

#### Examples

[`map "albers" 0 110`]()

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

[`width 500 map "albers" 0 110`]()

`width "-30" map "albers" 0 110`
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

[`height 700 map "albers" 0 110`]()

#### Errors

1. _Argument Map invalid._
2. _Argument must be a positive number._

---

# scale

**scale** number object -> object

#### Definition

Takes in a positive number and sets the scale of the map specified. The smaller the scale, the more 'zoomed in' the map is.

#### Examples

[`scale 100 map "albers" 0 110`]()

#### Errors

1. _Argument Map invalid._
2. _Argument must be a positive number._

---

# parallels

**parallels** number number object -> object

#### Definition

Takes in a latitude and longitude for the parallels of the graph specified.

#### Examples

[`parallels "29.5" "45.5" map "albers" 0 110`]()

#### Errors

1. _Argument Map invalid._
2. _Argument latitude is not a number._
3. _Argument longitude is not a number._

---