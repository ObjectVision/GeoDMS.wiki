---
title: Tile
permalink: /Tile/
---

## Tiled/segmented data

The [GeoDMS](/GeoDMS "wikilink") calculates with memory arrays. These
arrays can be split up in a set of smaller arrays for two reasons:

1.  If the array size exceeds the available internal memory (especially
    in 32 bits mode)
2.  performance

For one-dimensional [domain units](/domain_unit "wikilink"), the
resulting data is called **segmented**.

For two-dimensional [domain units](/domain_unit "wikilink") (grid) the
resulting data is called **tiled**.

The resulting [domain units](/domain_unit "wikilink") is called a Tiled
Domain. Use The [TiledUnit](/TiledUnit "wikilink") function to configure
a Tiled Domain.