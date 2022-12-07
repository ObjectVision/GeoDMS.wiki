---
title: Cos
permalink: /Cos/
---

*[Trigonometric functions](/Trigonometric_functions "wikilink")
cos(ine)*

## syntax

-   cos(*angle*)

## definition

cos(*angle*) results in the
[**cosine**](https://en.wikipedia.org/wiki/Cosine) of [data
item](/data_item "wikilink") *angle*.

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
[`attribute`](/attribute "wikilink")<float64>` cosAngle_rad (ADomain) := `**`cos`**`(Angle_rad);`

|          |                |          |                   |
|----------|----------------|----------|-------------------|
| Angle(°) | Angle_rad(rad) |          | **cosAngle_radA** |
| 0        | 0              | **1**    |                   |
| 30       | 0.52           | **0.87** |                   |
| 45       | 0.79           | **0.71** |                   |
| 420      | 7.33           | **0.5**  |                   |
| null     | null           | **null** |                   |

*ADomain, nr of rows = 5*

## see also

-   [sin](/sin "wikilink")
-   [tan](/tan "wikilink")