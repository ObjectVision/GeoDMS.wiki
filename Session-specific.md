---
title: Session-specific
permalink: /Session-specific/
---

## definition

Session-specific means calculation results are available for re-use
during a session, but are deleted when the application is closed.

These results need to be recalculated when a new session is started.
Session-specific is the opposite of
[persistent](/persistent "wikilink").

Calculation results that do not meet the conditions described in [cached
results](/Cached_Results "wikilink") are session-specific, partly stored
in the transient part of the CalcCache.

## session-specific functions

Some functions result in calculation results that are related to the
[GeoDMS](/GeoDMS "wikilink") session with which they are calculated.

Think for example of the [GeoDMSVersion](/GeoDMSVersion "wikilink")
function, a new session with another version of the
[GeoDMS](/GeoDMS "wikilink") would result in different results.

These functions are called session-specific. Direct or any indirect
results of these functions are always session-specific.

## composite functions

Functions that generate [subitems](/subitem "wikilink") (for example
[subset](/subset "wikilink") or [griddist](/griddist "wikilink")) are
defined as composite functions.

Although they are not depending on the session, their direct results
(generated [subitems](/subitem "wikilink")) are session-specific.

Indirect results, calculated with [expressions](/expression "wikilink")
that are not only direct references to such
[subitems](/subitem "wikilink"), can however be stored persistently. In
this way they differ from the session-specific functions.

## store results persistently

If in a calculation chain a session-specifc function is used, the whole
chain needs to be recalculated when a new session is started. This is
time consuming and can in many cases be avoided.

Often the session-specific function is used in an [iif](/iif "wikilink")
(or [switchcase](/switchcase "wikilink")) function in which for example
the [expression](/expression "wikilink") to be calculated depends on the
running GeoDMSVersion.

In these cases, the [iif](/iif "wikilink") function can be configured in
an [indirect expression](/Indirect_expressions "wikilink"), so the
[GeoDMSVersion](/GeoDMSVersion "wikilink") function will no longer occur
in the derived [expression](/expression "wikilink").

For composite functions a way to store these results persistently is
presented in the following example:

[`attribute`](/attribute "wikilink")<float32>` DistTo            (TestGrid) := gridgist(resistance/grid,Test/PointSet/gridnr, const(0, Test/PointSet, impedance));`
[`attribute`](/attribute "wikilink")<float32>` session_specific  (TestGrid) := DistTo; `
[`attribute`](/attribute "wikilink")<float32>` persistent        (TestGrid) := DistTo + float32(0);`

In this example the [attribute](/attribute "wikilink") session_specific
will not be stored persistently, as the
[expression](/expression "wikilink") is a direct reference to the DistTo
[attribute](/attribute "wikilink"), a [subitem](/subitem "wikilink")
generated with the GridDist function.

The [expression](/expression "wikilink") of the
[persistent](/persistent "wikilink") item adds a value 0 to the
session_specific item, resulting in the same calculation result, but
being more then a reference now, the results of this calculation are now
stored in the [persistent](/persistent "wikilink") part of the
CalcCache.