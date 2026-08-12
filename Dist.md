*[[Geometric functions]] dist(ance)*

## syntax

- dist(*destination*, *origin*)

## definition

dist(*destination*, *origin*) calculates the **distance (as the crow flies) between *origin* and *destination* points** of the same [[domain unit]].

The resulting [[data item]] has a float32 [[value type]] without [[metric]]. Use the [[value]] function to convert the result to the requested [[values unit]].

## description

Use the [[sqrdist]] function if only the distance order is relevant as the sqrdist function calculates faster.

## applies to

- *destination* and *origin* are [[data items|data item]] with Point value type

## conditions

The values unit and domain unit of the *destination* and *origin* [[arguments|argument]] must match.

## example

```
attribute<meter> distOD (ADomain) := value(dist(destination, origin), meter);
```

| destination      | origin           | **distOD** |
|------------------|------------------|-----------:|
| xy(115135; 401331) | xy(115135; 401331) |  **0**     |
| xy(111793; 399501) | xy(111803; 399476) |  **26.9**  |
| xy(114883; 399339) | xy(114903; 399289) |  **53.9**  |
| xy(111323; 401804) | xy(111353; 401729) |  **80.8**  |
| xy(111701; 398796) | xy(111741; 398696) |  **107.7** |

*ADomain, nr of rows = 5*

## see also

- [[sqrdist]]

## extra: distance between points of different domains

If you want to calculate the distance to the nearest point between two different domains, the following example script can be used.

```
unit<uint32> from_domain  := plan 
{
   attribute<rdc_meter> geometry      := plan/geometry;
   attribute<to_domain> to_domain_rel := connect(to_domain/geometry, geometry);
   attribute<rdc_meter> geometry_to   := to_domain/geometry[to_domain_rel];

   attribute<meter> dist              := value(dist(geometry_to, geometry), meter);
}

unit<uint32> to_domain  := city
{
   attribute<rdc_meter> geometry := city/geometry;
}  
```