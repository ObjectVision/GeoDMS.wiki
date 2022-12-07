---
title: Tan
permalink: /Tan/
---

*[Trigonometric functions](/Trigonometric_functions "wikilink")
tan(gent)*

## syntax

-   tan(*angle*)

## definition

tan(*angle*) results in the
[**tangent**](https://en.wikipedia.org/wiki/Trigonometric_functions) of
[data item](/data_item "wikilink") *angle*.

## description

[data item](/data_item "wikilink") *angle* need to be expressed in the
[unit](/unit "wikilink") radian (radiaal), the [SI
unit](https://en.wikipedia.org/wiki/International_System_of_Units) for
angles.

## applies to

[data item](/data_item "wikilink") *angle* with float32 or float64
[value type](/value_type "wikilink")

## since version

5.18

## example

[`attribute`](/attribute "wikilink")<float64>` Angle_rad    (ADomain) := Angle * pi() / 180.0;`
[`attribute`](/attribute "wikilink")<float64>` tanAngle_rad (ADomain) := `**`tan`**`(Angle_rad);`

|          |                |          |                   |
|----------|----------------|----------|-------------------|
| Angle(°) | Angle_rad(rad) |          | **tanAngle_radA** |
| 0        | 0              | **1**    |                   |
| 30       | 0.52           | **0.58** |                   |
| 45       | 0.79           | **1**    |                   |
| 420      | 7.33           | **1.73** |                   |
| null     | null           | **null** |                   |

*ADomain, nr of rows = 5*

## see also

-   [sin](/sin "wikilink")
-   [cos](/cos "wikilink")
-   [atan](/atan "wikilink")