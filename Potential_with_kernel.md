---
title: Potential with kernel
permalink: /Potential_with_kernel/
---

*[Configuration examples](/Configuration_examples "wikilink") Potential
with Kernel*

## introduction

The potential function performs a [neighborhood
operation](https://geogra.uah.es/patxi/gisweb/NOModule/NOtheorylesson.htm).
It computes an output grid where the resulting value for each cell is
the sum of the values of all the input cells within a specified
neighborhood around that cell.

This specified neighborhood is defined by the
[kernel](/kernel "wikilink") (also known as distance matrix). In ArcGIS
the operation is known as
[focalsum](http://webhelp.esri.com/arcgisdesktop/9.3/index.cfm?TopicName=focalsum)
(part of focal statistics).

Within the [GeoDMS](/GeoDMS "wikilink") [potential
calculations](/Neighbourhood_Potential "wikilink") are implemented using
a [Convolution](/Convolution "wikilink") by [Fast Fourier Transformation
(FFT) algorithm](https://nl.wikipedia.org/wiki/Fast_Fourier_transform).
This makes potential calculations much faster than
[focalsum](http://webhelp.esri.com/arcgisdesktop/9.3/index.cfm?TopicName=focalsum)
calculations, especially with large [kernels](/kernel "wikilink").

## in use for

Neighborhood operations are for instance used to:

-   model the attractivity of a [land use](/Land_Use "wikilink") type in
    a suitability map based on the distance to for example an airport or
    a shopping area. a distance decay function can be used in the
    [kernel](/kernel "wikilink") to model the diminishing attractivity.
-   spread out densities of target groups, for instance inhabitants
    above 65 years old. They are often concentrated on a few locations
    (old age or nursing homes). The potential operation can be used to
    get a clear view of the density of an area and help to prevent in
    tracing back data to individual persons (often not allowed under
    [AVG](https://nl.wikipedia.org/wiki/Algemene_verordening_gegevensbescherming)/[GDPR](https://en.wikipedia.org/wiki/General_Data_Protection_Regulation)
    regulations).

## example

The example originates from a performance contest of the [Spatial
Analysis department of the Vrije Universiteit
Amsterdam](https://spinlab.vu.nl). In the contest a 1 km world wide grid
and a 50 km kernel were used.

[`container`](/container "wikilink")` contest`
`{   `
`   `[`unit`](/unit "wikilink")<fpoint>`  WorldBaseUnit;`
`   `[`unit`](/unit "wikilink")<float32>` potential;`

`   `[`container`](/container "wikilink")` Kernel`
`   {`
`      `[`unit`](/unit "wikilink")<uint32>` Dist2Range;`
`      `[`unit`](/unit "wikilink")<spoint>` pot50km := range(spoint, point(-50s, -50s), point(51s, 51s))`
`      {`
`         `[`attribute`](/attribute "wikilink")<Dist2Range>` distMatr  := dist2(point(0s, 0s, .), Dist2Range);`
`         `[`attribute`](/attribute "wikilink")<Potentiaal>` AbsWeight := distMatr <= 2500 ? 1s : 0s;`
`      }`
`   }`
`   `[`container`](/container "wikilink")` SourceData`
`   {`
`      `[`unit`](/unit "wikilink")<wpoint>` wetlands`
`      :   Descr           = "Arc/Info binary grid"`
`      ,   `[`StorageName`](/StorageName "wikilink")`     = "%sourcedatadir%/SpaceToGo/wetlands1"`
`      ,   `[`StorageType`](/StorageType "wikilink")`     = "gdal.grid"`
`      ,   `[`DialogData`](/DialogData "wikilink")`      = "WorldBaseUnit"`
`      ,   `[`StorageReadOnly`](/StorageReadOnly "wikilink")` = "True"`
`      {`
`          `[`unit`](/unit "wikilink")<wpoint>`     World1kmGrid := TiledUnit(point(1024w, 1024w,.));`
`          `[`attribute`](/attribute "wikilink")<uint8>` ReadData  (World1kmGrid);`
`          `[`attribute`](/attribute "wikilink")<bool>`  IsWetLand (World1kmGrid) := ReadData == 1b;`
`      }`
`  }`
`  `[`container`](/container "wikilink")` Result`
`  {`
`    ''' `[`attribute`](/attribute "wikilink")<float32>` Potential50km (SourceData/wetlands/World1kmGrid) := potential(`
`            `**`float32(SourceData/wetlands/IsWetLand)`**
`           `**`,float32(kernel/pot50km/AbsWeight)`**
`       )`
`     ,  `[`StorageName`](/StorageName "wikilink")` = "%LocalDataProjDir%/Potential50km_float32.tif";`
`   }`
`}`

## explanation

In the example two [grid domains](/Grid_Domain "wikilink") are in use

1.  A [geographic](/geography "wikilink") grid with values from which
    the [attribute](/attribute "wikilink") *isWetland* is derived, read
    from an [Arc Info Binary Grid](/Arc_Info_Binary_Grid "wikilink").
    The files for this grid are stored in a *%SourceDataDir%/SpaceToGo*
    folder.
2.  A non geographic grid domain (the values are not related to a
    location on the earth surface), a so-called
    [kernel](/kernel "wikilink"), in the example named: *pot50km*.

The actual [potential](/potential "wikilink") calculations is perfomed
in the bold line. Both [arguments](/argument "wikilink") are converted
to float32 [value types](/Value_Type "wikilink"), as this is required
for the [potential](/potential "wikilink") function.

The calculated results are stored in a [GeoTiff](/GeoTiff "wikilink")
file called: *potential50km_tiff*.

## performance

Using the
[focalsum](http://webhelp.esri.com/arcgisdesktop/9.3/index.cfm?TopicName=focalsum)
function in ArcGIS, this example from the contest took more than 24
hours to calculate. In the [GeoDMS](/GeoDMS "wikilink"), on a similar
machine, it took a few minutes to calculate the same results with the
[potential](/potential "wikilink") function.