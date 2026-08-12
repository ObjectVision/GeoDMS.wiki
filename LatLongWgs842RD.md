*[[Geometric functions]] LatLongWgs842RD*

## syntax

- LatLongWgs842RD(*geometry*, *value type*)

## definition

LatLongWgs842RD(*geometry*, *value type*) converts the [[geometry]] [[argument]], expressed in the [LatLong coordinate system](https://en.wikipedia.org/wiki/Geographic_coordinate_system) towards the [Dutch RD coordinate system](https://nl.wikipedia.org/wiki/Rijksdriehoeksco%C3%B6rdinaten).

The second optional argument is the *[[value type]]* of the resulting [[data item]].

## applies to

data item *geometry* with Point value type

## since version

5.44

## example

```
attribute<dpoint> district_rd (DDomain, polygon) := LatLongWgs842RD(district_LatLong, dpoint);
```

| district_LatLong                |          **district_rd**    |
|---------------------------------|-----------------------------|
| {21: {51.6145901, 4.7924961}{51 | **{21: xy(113810; 403025){4** |
| {17: {51.5962592, 4.7849284}{51 | **{17: xy(113269; 400990){4** |
| {19: {51.5986213, 4.8113099}{51 | **{19: xy(115099; 401238){4** |

*DDomain, nr of rows = 3*

## see also

- [[RD2LatLongWgs84]]
- [[RD2LatLongGE]]
- [[RD2LatLongEd50]]
- [[RD2LatLong]]