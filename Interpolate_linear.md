---
title: Interpolate linear
permalink: /Interpolate_linear/
---

*[Rescale functions](/Rescale_functions "wikilink") interpolate_linear*

## syntax

-   interpolate_linear(*new*, *org*, *a*)

## definition

interpolate_linear(*new*, *org*, *a*) **interpolates** the values of
attribute *a* towards the [domain unit](/domain_unit "wikilink") of
[attribute](/attribute "wikilink") *new*.

Attribute *org* contains a reference to values (often timestamps) for
which [attribute](/attribute "wikilink") *a* is known.

Attribute *new* contains values in the same range as the *org*
[attribute](/attribute "wikilink"). The
[attribute](/attribute "wikilink") *a* will be interpolated towards
these new values.

The resulting [attribute](/attribute "wikilink") has the same [values
unit](/values_unit "wikilink") as [attribute](/attribute "wikilink") *a*
and the same [domain unit](/domain_unit "wikilink") as
[attribute](/attribute "wikilink") *new*.

## applies to

[attributes](/attribute "wikilink") *new*, *org* and *a* with Numeric
[value type](/value_type "wikilink")

## conditions

The [domain units](/domain_unit "wikilink") of
[attribute](/attribute "wikilink") *org* and *a* must match.

## since version

5.55

## example

[`attribute`](/attribute "wikilink")<float32>` Quantity (Output) := `**`interpolate_linear`**`(Output/Yr, Decades/TimeStamp, Decades/Quantity);`

|           |             |              |
|-----------|-------------|--------------|
| Output/Yr |             | **Quantity** |
| 2000      | **15763**   |              |
| 2001      | **15573.6** |              |
| 2002      | **15384.2** |              |
| 2003      | **15194.8** |              |
| 2004      | **15005.3** |              |
| 2005      | **14815.9** |              |
| 2006      | **14626.5** |              |
| 2007      | **14437.1** |              |
| 2008      | **14247.7** |              |
| 2009      | **14058.3** |              |
| 2010      | **13868.9** |              |

*domain Output, nr of rows = 11*

|                   |                  |
|-------------------|------------------|
| Decades/TimeStamp | Decades/Quantity |
| 2000              | 15763            |
| 2010              | 13868.9          |

*domain Decades, nr of rows = 2*