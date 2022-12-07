---
title: Update Mechanism
permalink: /Update_Mechanism/
---

*[CalcCache](/CalcCache "wikilink") Update Mechanism*

## status of calculated results

The focus in the [GeoDMS](/GeoDMS "wikilink") is on a controlled and
fast calculation process. Still, when the number of calculation steps
increases and the datasets become larger, the time to calculate end
results can become substantial.

As the [GeoDMS](/GeoDMS "wikilink") is also intended to work with in an
interactive manner, in which multiple alternatives need to be
calculated, evaluated and (re)adapted, it is essential to limit the
calculation speed but also to make full potential of the fact that
certain (intermediate) results are already calculated and can be
re-used. For this reason, the [GeoDMS](/GeoDMS "wikilink") contains an
intelligent incremental update mechanism. This mechanism guarantees that
if data results are requested, they are always (made) valid, minimizing
the calculation speed. Only invalidated results are recalculated.

## (in)validated results

Calculation results are invalidated due to changes in:

1.  The direct and indirect [expressions](/expression "wikilink") used
    to calculate results;
2.  The [source data](/Data_source "wikilink") used.

After updating(recalculating) the invalidated calculation steps, all
results are valid again and can be presented to the user. Valid here
means the results are consistent with the most recent version of the
source data and configured expressions.

In order to re-use valid results, they can be stored in the
[CalcCache](/CalcCache "wikilink"), a collection of files on a hard
disk. See [Cached Results](/Cached_Results "wikilink") for more
information on which results are cached.