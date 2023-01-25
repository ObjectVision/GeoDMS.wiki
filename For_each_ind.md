*[[MetaScript functions]] for_each_ind*

## syntax

- for_each_ind(*options*, *other_arguments*)

## definition

The for_each_ind(*options*, *other_arguments*) group, the successor of the [[for_each]] function group, represents a family of functions, used to **generate a set of [[items|tree item]]** for each element of a [[domain unit]].

The suffix _ind indicates the for_each_ind is an indirect variant, in which the first [[argument]] *options* is a string of characters with the following options:<B>
n[e|t][d[n]v[n]][l][d][a[t][r]][s][c][u].

In this notation the name characters within brackets are optional.

The | character indicates one of the two namecharacters split by this | character need to be selected.

The namecharacters specified need to match with the relevant postfixes.
They represent:

- **n**: **[[name|tree item name]]** for each new item;
- **e:** **[[expression]]** for each new item;
- **i**: **[[integrity check]]** for each new item;
- **t**: **[[template]]** instantiated for each new item;
- **d**\[n\]: **domain unit** for each item, with optional a n for the name of the [[container]] where the domain units can be found, in case a set of different domain units are requested;
- **v**\[n\]: **[[values unit]]** for each item, with optional a n for the name of the container where the values units can be found, in case a set of different values units are requested;
- **x**\[n\]: **[[unit]]** spec for creating units.
- **l**: **label** for each new item;
- **d**: **description** for each new item;
- **a**: **[[storagename]]** for each new item, with an optional t for the storage type;
- **s**: **[[sqlstring]]** for each new item.
- **c**: **[[cdf]]** for each new item
- **u**: **[[url]]**[[Property]] for each new item

## description

A for_each_ind function is used to derive a set of new tree items, based
on the occuring values of [data items](data_item "wikilink") in a
[domain](domain_unit "wikilink").

Different [data items](data_item "wikilink") of this same
[domain](domain_unit "wikilink") can be used to specify the name,
label, description etc. for the new set of [tree
items](tree_item "wikilink").

A [template](template "wikilink") is used if the new items also request
[subitems](subitem "wikilink"). Often an
[expression](expression "wikilink") is configured for the new items, in
case for this expression elements from the origin
[domain](domain_unit "wikilink") are needed, the expression is usually
[indirect](indirect_expressions "wikilink").

If a [domain unit](domain_unit "wikilink")
[parameter](parameter "wikilink") is configured, a [values
unit](values_unit "wikilink") is also obligatory and vice versa.

If a [template](template "wikilink") is ONLY used to configure the
[domain](domain_unit "wikilink") and [values
unit](values_unit "wikilink") for the resulting [tree
items](tree_item "wikilink"), it is advised to use the
[domain](domain_unit "wikilink") and [values
unit](values_unit "wikilink") [arguments](argument "wikilink") in
stead of a template (as in the example).

The attribute used for naming the new items should contain values that
are allowed as [item names](Tree_item_name "wikilink"). If not, an
error is generated.

Starting from 7.163 the for_each function is in a process of being
substituted by the [for_each_ind](for_each_ind "wikilink") function,
more variants of the for_each function group will become obsolete with
the new [GeoDMS](GeoDMS "wikilink") versions

## since version

7.163

## examples

1:

[`container`](container "wikilink")` regions := `**`for_each_ind`**`( `
`       'nedvld'                                  `<span style="color:#008800">`// options `</span>
`      ,Relational/Region/Name                    `<span style="color:#008800">`// name`</span>
`      ,'Relational/Region/NrInhabitants[rel]'  `<span style="color:#008800">`  // expression`</span>
`      ,`[`void`](void "wikilink")`                                      `<span style="color:#008800">`// domain unit`</span>
`      ,uint32                                    `<span style="color:#008800">`// values unit`</span>
`      ,Relational/Region/Label                   `<span style="color:#008800">`// label`</span>
`      ,Relational/Region/Descr                   `<span style="color:#008800">`// description`</span>
`   );`

|              |     |               |       |       |
|--------------|-----|---------------|-------|-------|
| Name         | rel | NrInhabitants | Label | Descr |
| NoordHolland | 0   | 550           |       |       |
| ZuidHolland  | 1   | 1025          |       |       |
| Utrecht      | 2   | 300           |       |       |
| NoordBrabant | 3   | 300           |       |       |
| Gelderland   | 4   | 0             |       |       |

*result: Container regions with a parameter for each province, with as
value the NrInhabitants for this province. The name, expression, domain
and values unit, label and description for these parameters are
determined by the for_each_nedvld function.*

2:

[`container`](container "wikilink")` FactorData := `**`for_each_ind`**`( `
`       'ndvndacu'                                  `<span style="color:#008800">`// options`</span>
`      ,MetaData/Factors/Name                       `<span style="color:#008800">`// name`</span>
`      ,Geography/Albers1kmGrid                   `<span style="color:#008800">`  // domain unit`</span>
`      ,Units                                       `<span style="color:#008800">`// container with configuration of values units`</span>
`      ,MetaData/Factors/ValuesUnit              `<span style="color:#008800">`   // values units`</span>
`      ,MetaData/Factors/Descr                     `<span style="color:#008800">` // description`</span>
`      ,'%sourceDataProjDir%.ASC/'+FileName+'.asc' `<span style="color:#008800">` // storage name`</span>
`  );   `

*result: container Factordata with an attribute for each factor. These
factors are read from .asc storages. The name, domain and values unit,
description, storagename and cdf for these attributes are determined by
the for_each_ndvndacu function. The values units read from the data
item: MetaData/Factors/ValuesUnit(fourth argument) need to be direct
subitems of the Units(third argument) container.*

3:

[`container`](container "wikilink")` RegionGrids := `**`for_each_ind(`**
`        'nedvn'                                           `<span style="color:#008800">`// options`</span>
`      , UniqueRegionRefs/Values                           `<span style="color:#008800">`// name`</span>
`      ,'JrcFactorData/'+URR/Values+'[domain/grid_rel]'   `<span style="color:#008800">` // expression`</span>
`      ,domain                                             `<span style="color:#008800">`// domain unit`</span>
`      ,Geography/Regions                                  `<span style="color:#008800">`// container with configuration of values units`</span>
`      ,UniqueRegionRefs/Values                            `<span style="color:#008800">`// values units`</span>
`); `

*result: container RegionGrids with an attribute for each
UniqueRegionRefs. The name, expression, domain and values unit for these
attributes are determined by the for_each_nedvn function. The values
units read from the data item: UniqueRegionRefs/Values(fifth argument)
need to be direct subitems of the Geography/Regions(fourth argument)
container.*

4:

`container RegionGrids := `**`for_each_ind(`**
`      'ndvdatru'                                          `<span style="color:#008800">`// options `</span>
`     , period/Name                                        `<span style="color:#008800">`// name `</span>
`     , griddomain                                         `<span style="color:#008800">`// domain unit `</span>
`     , nrpersons                                          `<span style="color:#008800">`// values unit    `</span>
`     , 'urban population per cell'                        `<span style="color:#008800">`// description   `</span>
`     , '%SourceDataDir%/pop/' + period/name + '.tif'      `<span style="color:#008800">`// storage name (name of tiff files)`</span>
`     , gdal.grid                                          `<span style="color:#008800">`// storage type`</span>
`     , true                                               `<span style="color:#008800">`// StorageReadOnly status`</span>
`     , '%SourceDataDir%/meta/' + period/name + '.html'   `<span style="color:#008800">` // url, name of html files// values unit`
`   ); `

*result: container RegionGrids with an attribute for each period, read
from a tif file per period. The StorageReadOnly property is set to True
for each file. Furthermore descriptions and urls are configured for each
subitem.*