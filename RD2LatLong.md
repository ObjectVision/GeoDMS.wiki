*[[Geometric functions]] RD2LatLong*

## syntax

- RD2LatLong(*geometry*, *value type*)

## definition

RD2LatLong(*geometry*, *value type*) converts the [[geometry]] [[argument]], expressed in the [Dutch RD coordinate system](https://nl.wikipedia.org/wiki/Rijksdriehoeksco%C3%B6rdinaten) towards the [LatLong coordinate system](https://en.wikipedia.org/wiki/Geographic_coordinate_system).

The second optional argument is the *[[value type]]* of the resulting [[data item]].

## applies to

data item *geometry* with Point value type

## since version

5.44

## example

```
attribute<dpoint> district_LatLong (DDomain, polygon) := RD2LatLong(district_rd, dpoint);
```

| district_rd             | **district_LatLong**                |
|-------------------------|-------------------------------------|
| {21: xy(113810; 403025){4 | **{21: {51.6155134, 4.7928460}{51** |
| {17: xy(113269; 400990){4 | **{17: {51.5971804, 4.7852773}{51** |
| {19: xy(115099; 401238){4 | **{19: {51.5995428, 4.8116626}{51** |

*DDomain, nr of rows = 3*

## see also

- [[RD2LatLongWgs84]]
- [[LatLongWgs842RD]]
- [[RD2LatLongGE]]
- [[RD2LatLongEd50]]