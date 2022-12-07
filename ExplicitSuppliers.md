---
title: ExplicitSuppliers
permalink: /ExplicitSuppliers/
---

The ExplicitSuppliers [property](/property "wikilink") is used to
configure items that need to be updated before the item for which the
[property](/property "wikilink") is configured is updated.

An example is a [parameter](/parameter "wikilink") with a list of files
in a folder, needed to determine which files need to be read, needs to
be updated with a batch command.

This [parameter](/parameter "wikilink") can be configured as
ExplicitSupplier for the item that reads the file list.

ExplicitSuppliers can be combined with a semicolon (;) delimiter.