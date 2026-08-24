As described on the [[NameSpace]] page, the GeoDMS uses a search path to find referred [[tree items|tree item]]. [[Parent item]] names can be added to find in other branches.

Some branches are used multiple times in references, for example units in a Units container are often referred to from other branches. Instead
of having to configure the parent item Units/ for each item in the reference, the Using property can be added to make the GeoDMS aware items can also be found in another branch.

*The Using [[property]] is used to configure in which container, apart from the GeoDMS search path, referred items can be found.*

Example:
```
container Units
{
   unit<float32> meter;
   unit<spoint>  EuroPoints;
}
container SourceData: Using = "Units"
{
   attribute<meter> altitude (EuroPoints): StorageName = "%projDir%/data/grid/Elevation.asc";
}
```

The [[units|unit]] meter and EuroPoints can not be found in the search path of the altitude item. Two options to solve this:

1.  Add the parent name Units to both items meter and EuroPoints
2.  Configure the Using = "Units" property to the SourceData container, as in the example. This makes the GeoDMS aware items can also be found in the Units container.

Items in the Using property can be combined with the [semicolon (;)](https://en.wiktionary.org/wiki/semicolon) delimiter, e.g. Using =
"Units;SourceData" refers to both the Units and the Sourcedata container.

Using namespaces are searched in reverse order: with `Using = "Units;SourceData"`, `SourceData`
is searched before `Units`. Both are searched before the ordinary parent namespace, but after the
current container and its referred-item chain. The first matching name wins; later matches are
shadowed. See [[NameSpace]] for the complete search order.

Although Using properties are powerful to reduce code, they should be used carefully. Multiple Using properties make search paths complex and confusing. In most configurations they are only in use for Units, Classifications and sometimes Geography containers.
