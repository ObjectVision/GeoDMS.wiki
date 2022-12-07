---
title: Sin
permalink: /Sin/
---

*[Trigonometric functions](/Trigonometric_functions "wikilink") sin(e)*

## syntax

-   sin(*angle*)

## definition

sin(*angle*) results in the
[**sine**](https://en.wikipedia.org/wiki/Sine) of [data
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
[`attribute`](/attribute "wikilink")<float64>` sinAngle_rad (ADomain) := `**`sin`**`(Angle_rad);`

|          |                |          |                   |
|----------|----------------|----------|-------------------|
| Angle(°) | Angle_rad(rad) |          | **sinAngle_radA** |
| 0        | 0              | **0**    |                   |
| 30       | 0.52           | **0.5**  |                   |
| 45       | 0.79           | **0.71** |                   |
| 420      | 7.33           | **0.87** |                   |
| null     | null           | **null** |                   |

*ADomain, nr of rows = 5*

## see also

-   [cos](/cos "wikilink")
-   [tan](/tan "wikilink")