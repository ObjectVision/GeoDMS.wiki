*[[Geometric functions]] RD2LatLongGE*

## syntax

- RD2LatLongGE(*geometry*, *value type*)

## definition

RD2LatLongGE(*geometry*, *value type*) converts the [[geometry]] [[argument]], expressed in the [Dutch RD coordinate system](https://nl.wikipedia.org/wiki/Rijksdriehoeksco%C3%B6rdinaten) towards the [Wgs84](http://en.wikipedia.org/wiki/World_Geodetic_System)
projection used in [Google Earth](https://en.wikipedia.org/wiki/Google_Earth) ([Wgs84 projection](https://en.wikipedia.org/wiki/World_Geodetic_System) with a linear correction)

The second optional argument is the *[[value type]]* of the resulting [[data item]].

## applies to

data item *geometry* with Point value type

## since version

5.44

## example

```
attribute<dpoint> district_LatLongGE(DDomain, polygon) := RD2LatLongGE(district_rd, dpoint);
```

| district_rd             |  **district_LatLongGE**             |
|-------------------------|-------------------------------------|
| {21: xy(113810; 403025){4 | **{21: {51.6146385, 4.7925546}{51** |
| {17: xy(113269; 400990){4 | **{17: {51.5963092, 4.7849878}{51** |
| {19: xy(115099; 401238){4 | **{19: {51.5986712, 4.8113673}{51** |

*DDomain, nr of rows = 3*

## see also

- [[RD2LatLongWgs84]]
- [[LatLongWgs842RD]]
- [[RD2LatLongEd50]]
- [[RD2LatLong]]