---
title: Calculation management
permalink: /Calculation_management/
---

*[Expression](/Expression "wikilink") fast calculations: Calculation
Management*

## calculation management

-   Calculation rules are symbolically rewrittten to remove redundant
    calculation steps.
-   [CalcCache Management](/CalcCache "wikilink") to store intermediate
    results as long as they are still valid (no change of any used data
    value or calculation rule) and useful (queued calculations or GUI
    elements depend on it, which is administered by maintaining interest
    counts).
-   Optimize the path of calculation steps (for example in the trade off
    between calculating each country per year or each year per country).
-   Split up pre and post processing steps from the core calculations.