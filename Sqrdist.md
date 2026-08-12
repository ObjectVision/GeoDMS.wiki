*[[Geometric functions]] sq(ua)r(e)dist(ance)*

## syntax

- sqrdist(*destination*, *origin*)

## definition

sqrdist(*destination*, *origin*) calculates the square distance (as the crow flies) between *origin* and *destination* [[points|point]] of the same [[domain unit]].

The resulting [[data item]] has a float32 [[value type]] without [[metric]]. Use the [[value]] function to convert the result to the requested [[values unit]].

## description

The sqrdist calculates faster than the [[dist]] function and can be used if only the distance order is relevant.

## applies to

- *destination* and *origin* are data items with Point value type

## conditions

The values unit and domain unit of the *destination* and *origin* [[arguments|argument]] must match.

## example

```
attribute<m2> sqrdistOD (ADomain) := value(sqrdist(destination, origin), m2);
```

| destination      | origin           |**sqrdistOD**|
|------------------|------------------|------------:|
| xy(115135; 401331) | xy(115135; 401331) | **0**       |
| xy(111793; 399501) | xy(111803; 399476) | **725**     |
| xy(114883; 399339) | xy(114903; 399289) | **2900**    |
| xy(111323; 401804) | xy(111353; 401729) | **6525**    |
| xy(111701; 398796) | xy(111741; 398696) | **11600**   |

*ADomain, nr of rows = 5*

## see also

- [[dist]]