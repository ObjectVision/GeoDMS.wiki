---
title: Origin Destination matrix (trip table)
permalink: /Origin_Destination_matrix_(trip_table)/
---

## introduction

An [origin/destination matrix (trip
table)](/wikibooks:Fundamentals_of_Transportation/Destination_Choice "wikilink")
relates origins to destinations. The relation is the travel
[impedance](/impedance "wikilink"), usually based on
[network](/Network_functions "wikilink") calculations.

## matrix versus table

[alt=\|border](/File:MatrixVersusTable.png "wikilink")

*matrix(left) versus table(right) with as
[impedance](/impedance "wikilink") travel time in minutes*

-   In the **matrix** the number of rows and colums are the same.  

<!-- -->

-   In the **table** each row describes the impedance between one origin
    and one destination. This format can also be used if not all
    [impedance](/impedance "wikilink")s are relevant, e.g. if the cut
    off is used to only calculate distances within 1 kilometer or 15
    minutes.

With the [GeoDMS](/GeoDMS "wikilink") matrices can be transformed to
tables and vice versa, see the configuration example: [Convert OD long
to wide format](/Convert_OD_long_to_wide_format "wikilink"). In this
example long is a synonym for table and wide for matrix.

## applications

We calculated s [PC4 travel time matrix for Nederland van
Boven](/PC4_travel_time_matrix_for_Nederland_van_Boven "wikilink")(page
in Dutch). This matrix contains the travel time from each postal zone
(PC4) to each other zone in The Netherlands. The matrix is e.g.used for
[this analysis on
nu.nl](https://www.nu.nl/binnenland/2684618/bereikbaarheid-in-nederland.html?redirect=1)