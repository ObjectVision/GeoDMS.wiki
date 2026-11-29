*[[File, Folder and Read functions]] makeDir(ectory)*

## syntax

- makeDir(*target_foldername*)

## definition

makeDir(*target_foldername*) **creates a new folder** *target_foldername*, if it does not yet exist.

## description

In the GeoDMS use forward slashes (/) in path names instead of backward slashes.

In [[restricted mode|Restricted-mode]] *makeDir* makes a folder only inside the LocalData folder or the export folder; elsewhere the item fails.

## applies to

[[data item]] or [literal](https://en.wikipedia.org/wiki/Literal_(computer_programming)) *target_foldername* with string [[value type]]

## example

```
parameter<string> newFolder := makeDir('c:/tmp');
```

*result: updating this parameter creates a new folder: c:\tmp.*