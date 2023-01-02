---
title: Tmp CalCache no longer in use
permalink: /Tmp_CalCache_no_longer_in_use/
---

*[Recent Developments](/Recent_Developments "wikilink"): Tmp CalCache no
longer in use*

The .tmp part of the [CalcCache](/CalcCache "wikilink") was used to
store non persistent intermediary results on disk, during a
[GeoDMS](/GeoDMS "wikilink") session.

Since 7.196 all non-persistent intermediary results are not longer
stored on disk, but in the (system page file backed) heap.

EmptyWorkingSet is called when in stress. Removing the tmp CalcCache
increases performance as it limits the disk I/O.