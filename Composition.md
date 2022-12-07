---
title: Composition
permalink: /Composition/
---

The composition type indicates how a sequence of coordinates need to be
interpreted.

The [GeoDMS](/GeoDMS "wikilink") supports two composition types:

1.  **arc**: an [arc](/arc "wikilink"), consists of at least a start and
    end point and 0 or more intermediates per entry.
2.  **poly** or **polygon**, consist of at least three points per entry,
    the last and first point need to be the same to create a closed
    [polygon](/polygon "wikilink").

The composition type is configured for [feature
attributes](/feature_attribute "wikilink") of [arcs](/arc "wikilink")
and [polygons](/polygon "wikilink") with the keyword **arc** or
**polygon** in the same brackets as the [domain
unit](/domain_unit "wikilink"). A comma separates [domain
units](/domain_unit "wikilink") and the composition type, the order is
irrelevant.

For [point](/point "wikilink") [feature
attributes](/feature_attribute "wikilink") no composition type has to be
configured.