---
title: Subexpressions
permalink: /Subexpressions/
---

The [GeoDMS](/GeoDMS "wikilink") splits
[expressions](/expression "wikilink") into atomic steps, called
subexpressions.

Assume the following expression is configured: A + B + C. The
[GeoDMS](/GeoDMS "wikilink") first calculates the result of the
subexpression: A + B. Next, item C is added to the intermediary result.

## reasons

This splitting up of [expressions](/expression "wikilink") in their
atomic steps is done for two reasons:

1.  If in another [expression](/expression "wikilink") the result of the
    subexpression: A + B is used too, for example in an expression: A +
    B + D, the result of the subexpression A + B can be re-used.
2.  Expressions can refer to a large number of [data
    items](/data_item "wikilink"). If all these [data
    items](/data_item "wikilink") need to be loaded and kept in internal
    memory, the size of this memory can become a problem. By dividing
    expression in atomic steps, this problem can be solved.

## CalcCache

The results of subexpressions (like on our example A + B) that do not
match exactly with the [expression](/expression "wikilink") of a [data
item](/data_item "wikilink") are not stored persistently. They might be
available for re-use in the current session (see
[CalcCache](/CalcCache "wikilink")), but are deleted when the
application is closed.

The result of the full [expression](/expression "wikilink") (like in our
example A + B + C) can be stored persistently in the
[CalcCache](/CalcCache "wikilink"), if the other conditions for caching
results are met.