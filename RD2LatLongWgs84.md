*[[Geometric functions]] RD2LatLongWgs84*

## syntax

- RD2LatLongWgs84(*geometry*, *value type*)

## definition

RD2LatLongWgs84(*geometry*, *value type*) converts the [[geometry]] [[argument]], expressed in the [Dutch RD coordinate system](https://nl.wikipedia.org/wiki/Rijksdriehoeksco%C3%B6rdinaten) towards the [Wgs84](http://en.wikipedia.org/wiki/World_Geodetic_System)
projection of the [LatLong coordinate system](http://en.wikipedia.org/wiki/Geographic_coordinate_system).

The second optional argument is the *[[value type]]* of the resulting [[data item]].

## applies to

data item *geometry* with Point [[value type]]

## since version

5.44

## example

```
attribute<dpoint> district_LatLongWgs84 (DDomain, polygon) := RD2LatLongWgs84(district_rd, dpoint);
```

| district_rd             | **district_LatLongWgs84**           |
|-------------------------|-------------------------------------|
| {21: xy(113810; 403025){4 | **{21: {51.6145901, 4.7924961}{51** |
| {17: xy(113269; 400990){4 | **{17: {51.5962592, 4.7849284}{51** |
| {19: xy(115099; 401238){4 | **{19: {51.5986213, 4.8113099}{51** |

*DDomain, nr of rows = 3*

## see also

- [[LatLongWgs842RD]]
- [[RD2LatLongGE]]
- [[RD2LatLongEd50]]
- [[RD2LatLong]]