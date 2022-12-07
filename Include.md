---
title: Include
permalink: /Include/
---

To structure a [GeoDMS](/GeoDMS "wikilink") configuration, we advise to
organise [configuration files](/Configuration_File "wikilink")
thematically.

Logical parts of the configuration ([units](/unit "wikilink"),
[classification schemes](/Classification "wikilink"),
[geography](/geography "wikilink")) are configured in separate
[configuration files](/Configuration_File "wikilink").

With the Include statement a branch of the tree, stored in a separate
[configuration file](/Configuration_File "wikilink"), is added to the
configuration.

The hierarchical structure of the included files need to correspond with
the subfolder structure on disk. A [configuration
file](/Configuration_File "wikilink") with units, included in the root
level of a project configuration, needs to be located in the subfolder
with the name of the root [configuration
file](/Configuration_File "wikilink") (excluding the extension .dms).
[Configuration files](/Configuration_File "wikilink") at lower levels in
the configuration need to be located in subsubfolders.

## syntax

Include statements are not configured as
[properties](/property "wikilink") of [tree
items](/tree_item "wikilink"), but as separate statements.

Use the keyword include, preceded by a \# character and the
[configuration file](/Configuration_File "wikilink"), name between the
less than(\<) and greater than(>) characters for each included file, see
example.

## example

`container LandUseAllocationProject`
`{`
`   #include <Units.dms>`
`   #include <Classifications.dms>`
`   #include <SourceData.dms>`
`   #include <ScenarioComponents.dms>`
`}`