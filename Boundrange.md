*[[Unit functions]] boundrange*

## syntax

- BoundRange(*unit*)

## definition

BoundRange(*unit*) results in a [[parameter]] with the **size of the range** of the *unit* [[argument]].

The [[values unit]] of the resulting parameter is the *[[unit]]* argument.

## applies to

- unit *unit* with Numeric or Point value type

## example

```
unit<float32>      domainB: nrofrows = 6;
parameter<domainB> boundrange_domainB := BoundRange(domainB);
```

*result boundrange_domainB = 6*

## see also

- [[upperbound]]
- [[lowerbound]]
- [[boundcenter]]