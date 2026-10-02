Conversion [[functions|operators and functions]] are used to convert [[value types|value type]], round [[data items|data item]] or use different notations.

Examples how to convert coordinates can be found [[here|coordinate conversions]].

- [[uint2(u2)|uint2]]
- [[uint4(u4)|uint4]]
- [[uint8(b)|uint8]]
- [[uint16(w)|uint16]]
- [[uint32(u)|uint32]]
- [[uint64(u64)|uint64]]
- [[int8(c)|int8]]
- [[int16(s)|int16]]
- [[int32(i)|int32]]
- [[int64(i64)|int64]]
- [[float32(f)|float32]]
- [[float64(d)|float64]]
- [[string]]
- [[bool]]

**Since GeoDMS 20.22.0** a [[float32]] or [[float64]] value converted to an integer type is checked against the range of that type whatever the precision of the float, and gives [[null]] when it lies outside it. The check could be skipped where the integer type has at least as many bits as the float has for its mantissa, so that a number outside the range could become a wrong number instead of null: [[uint64]] of 2^64 gave 9223372036854775808.


<!-- -->

- [[spoint]]
- [[wpoint]]
- [[ipoint]]
- [[upoint]]
- [[fpoint]]
- [[dpoint]]
- [[spolygon]]
- [[wpolygon]]
- [[ipolygon]]
- [[upolygon]]
- [[fpolygon]]
- [[dpolygon]]

<!-- -->

-   [[round]]
-   [[round_64]]
-   [[roundUp]]
-   [[roundUp_64]]
-   [[roundDown]]
-   [[roundDown_64]]
-   [[roundToZero]]
-   [[roundToZero_64]]

<!-- -->

-   [[value]]
-   [[convert]]
-   [[rounded_convert]]

<!-- -->

-   [[rgb]]
-   [[AsHex]]

- Void - *cast towards the void value type*
