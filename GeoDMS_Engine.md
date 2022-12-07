---
title: GeoDMS Engine
permalink: /GeoDMS_Engine/
---

The [GeoDMS](/GeoDMS "wikilink") Engine is the core of the
[GeoDMS](/GeoDMS "wikilink") software.

[<File:GeoDMSEngine> w400.png](/File:GeoDMSEngine_w400.png "wikilink")

The Engine parses [GeoDMS](/GeoDMS "wikilink") [configuration
files](/Configuration_file "wikilink") and controls an efficient
calculation process.

Results are calculated when requested by views in the [GeoDMS
GUI](/GeoDMS_GUI "wikilink") or by updates from the
[GeoDMSRun](/GeoDMSRun "wikilink"). Requested results are translated by
the engine in a depedency tree of items that need to be calculated, a
[CalcCache](/CalcCache "wikilink") is used to store intermediate
results.

In the configuration a lage set of [Operators and
functions](/Operators_and_functions "wikilink") can be configured.
Efficient algorithms to calculated these [Operators and
functions](/Operators_and_functions "wikilink") are part of the Engine.

## software

The engine consists of a set van dll's written in
[C++](https://en.wikipedia.org/wiki/C%2B%2B).