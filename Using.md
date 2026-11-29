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

## how a path in Using is found

The paths in a Using are found one after the other. A path that starts with a dot is read as it is written, from the container of the item that has the Using: `.` is that container, `..` its parent, `...` the parent of that, and each name after the dots is a direct [[subitem]] of the item before it, as in an [[expression|Expression-elements]]. Such a path is not looked up from the containers that the other paths in the same Using found. A path whose dots climb above the root of the configuration is not found.

A path without a dot is looked up first from the containers that the paths before it found, the last one first, as a reference written in that container would be, and only then from the container of the item. With `Using = "Units;Lookups/Inner"`, `Lookups/Inner` is first looked for from `Units`, which includes the parents of `Units`.

Example:

```
container Model
{
   container Units   { unit<float32> meter; }
   container Lookups { container Inner { parameter<float32> one := 1f; } }
   container Lib
   {
      container Lookups { container Inner { parameter<float32> one := 2f; } }
      container Deeper
      {
         container A: Using = "Units;.../Lookups/Inner" { parameter<meter> x := value(one, meter); }
         container B: Using = "Units;../Lookups/Inner"  { parameter<meter> x := value(one, meter); }
      }
   }
}
```

`Lib/Deeper` is the container of `A` and `B`. From there `...` is `Model`, so `A` uses `Model/Lookups/Inner` and `A/x` is 1, and `..` is `Lib`, so `B` uses `Lib/Lookups/Inner` and `B/x` is 2. Each path names the same container when it stands alone or first in the Using.

A [[template]] instance gives each item it copies a Using of this kind: a container inside the template that the original uses becomes a path from the container of the copy, with dots where it goes up, so that the copy uses the copy of that container in the instance. A container outside the template is given by its full name.

Although Using properties are powerful to reduce code, they should be used carefully. Multiple Using properties make search paths complex and confusing. In most configurations they are only in use for Units, Classifications and sometimes Geography containers.
