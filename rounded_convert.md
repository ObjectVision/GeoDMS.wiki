*[[Conversion functions]] rounded_convert*

## definition

The rounded_convert function is similar to the [[convert]] function, except that the value is rounded to the nearest integer, instead of taking off the decimals. 

In the following example, the 2.60 euro in float32 representation is not exactly 2.60, as this does not exist in fractionals. Instead, it is 2.599999, and if (after multiplying by 100) rounded, it will become 259. To ensure this conversion behaves as expected, use the [[rounded_convert]] function. 

```
unit<float32> Euro      := baseunit('euro', float32);
unit<uint16>  Ct        := uint16(0.01f * euro);

parameter<euro> euros           := 2.60[euro];
parameter<Ct>   centen          := convert(euros, Ct);
parameter<Ct>   centen_rounded  := rounded_convert(euros, Ct);
```




