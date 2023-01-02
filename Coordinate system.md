---
title: Coordinate system
permalink: /Coordinate_system/
---

## Introduction

[Geographic](/wikipedia:Geography "wikilink") data describes
objects/subjects/processes on the earth surface for which the location
on this surface is relevant. As the earth is a
[sphere/ellips](/wikipedia:Sphere "wikilink"), a [map
projection](/wikipedia:Map_projection "wikilink") is needed to project
these locations in a two-dimensional plane. This two-dimensional plane
can be described by a [geographic coordinate
system](/wikipedia:Geographic_coordinate_system "wikilink").

The coordinate system of a [GeoDMS](/GeoDMS "wikilink") project is
defined by it's [coordinate
unit](/How_to_configure_a_coordinate_system "wikilink"), defining how
the coordinates need to be interpreted, in terms of their
[metric](/metric "wikilink") (meters, degrees) and their origin.

In a [GeoDMS](/GeoDMS "wikilink") project usually one coordinate system
is used, although source data can be available in different coordinate
systems. But most functions only support calculating with data in the
same coordinate system, which also applies to visualization data in a
map view.

Therefore [coordinate conversions](/coordinate_conversions "wikilink")
can be used to convert data between and within coordinate systems.

In working with coordinate systems, it is important to make the
following distinction:

## a cartesian system

Most [GeoDMS](/GeoDMS "wikilink") applications use a cartesian
coordinate system, like in the Netherlands the Rijksdriehoekcoördinaten.

A Cartesian coordinate system is een
[orthogonal](/wikipedia:Orthogonality "wikilink") coordinate system in
which the [distance](/wikipedia:Distance "wikilink") between two
coördinate lines is constant in a [length](/wikipedia:Length "wikilink")
unit.

This means the [Pythagorean
theorem](/wikipedia:Pythagorean_theorem "wikilink") can be used to
calculate distances, which is an important assumption in
[GeoDMS](/GeoDMS "wikilink") functions like [dist](/dist "wikilink") and
[connect info](/connect_info "wikilink").

## or a geographic coordinate systems based on longitude and latitude

Within the [GeoDMS](/GeoDMS "wikilink") is possible to configure
coordinate systems based on
[lat](/wikipedia:Latitude "wikilink")/[long](/wikipedia:Longitude "wikilink")
coordinates.

Be carefull in interpreting the results of functions that assume the
[Pythagorean theorem](/wikipedia:Pythagorean_theorem "wikilink") can be
used like [dist](/dist "wikilink") and [connect
info](/connect_info "wikilink").

## see also

-   [coordinate conversion](/Coordinate_conversions "wikilink")