*[[Miscellaneous functions]] PhaseContainer*

## syntax

- PhaseContainer(_container_, _string message_)

## description

PhaseContainer calculates all [[subitem]]s in the specified _[[container]]_ that are made available to consumers as subitems of the resulting container and posts the configured _string message_ in the EventLog when finished before any of the resulting subitems can be used. This forces the scheduler to first complete a set of calculations before commencing on a subsequent set.

Starting from version 14.4.0, any calculation task that is scheduled after the calculation of a fenced container will only start after the calculation of all fenced tasks is completed, thus enabling a modeller to synchronize memory-intensive sub-tasks and limit simultaneous memory allocation for such separated sub-tasks.

Note that this operator is especially effective when using it to denote a 'calculation block' of which all preparatory steps can be removed from memory when finished calculating. Then, only the result (in the PhaseContainer) is kept in memory and ready for use in the next step in the model.

If the message is all that is wanted and the serialisation is not, use [[CalcAndWrite]] instead: it posts the same kind of message when an item has finished calculating, without fencing anything.

## a phase only runs when something reaches it

A PhaseContainer is not executed because it exists; it is executed because something asks for it. There are two ways to reach one:

- an item outside the phase uses the **data** of one of its members, for example `phase/result` in a calculation rule, or
- the phase **container itself** is updated, for example by naming it in [[ExplicitSuppliers]] or by requesting it on the GeoDmsRun command line.

**Since GeoDMS 20.17.0** a member of a phase also counts. Before that release only the container itself did, and reaching only members left the phase silently inert: the work behind the fence still ran, but unfenced and without a message. This is easy to hit without noticing, because the common way to sequence exports does not use the data of anything:

```
parameter<string> Generate := 'Ready', ExplicitSuppliers = "WriteResults";
container Results := PhaseContainer(GetResults, 'Results for ' + Tile_name);

// elsewhere, the driver that pulls the tiles:
parameter<string> Step := 'Ready', ExplicitSuppliers = "PerTile/tile_0/Results/Generate";
```

Here nothing ever asks for the *value* of `Results/Generate`; the string `'Ready'` only exists to carry the supplier relation. Up to GeoDMS 20.16.0 such a configuration produced correct results, produced no `PhaseContainer(...)` message at all, and enforced no ordering, while still paying for the fence's bookkeeping.

**What changes when you upgrade.** A configuration written this way now actually gets the serialisation it asked for. Expect two visible differences: `PhaseContainer(...)` messages that never appeared before start appearing in the EventLog, and work that used to overlap may now be held back until the phase in front of it has completed. If a model got faster than intended because its fences were inert, this is where that shows up. Removing a fence that was only ever inert is the way to get the old behaviour back.

## what the message means

The `PhaseContainer(<n>): <message>` line reports that the phase result has been **delivered to a consumer**, not that the work behind the phase has just finished. The work is started when the phase is reached; the message follows when a consumer collects the result.

The practical consequence is that a phase with no eager consumer reports late. If several independent phases are collected by one expression, for example

```
parameter<string> Generate := ='add(' + AsList('PerTile/' + Tiles/name + '/Results/Generate', ',') + ')';
```

then every tile's work runs in turn, but all their messages appear together at the very end, when the collecting expression finally pulls them. A phase whose result is consumed immediately -- as in `attribute<float64> work (domain) := ... phase/Tile_name ...` -- reports on time.

If you use these messages as per-tile progress reporting, give each phase an eager consumer: let tile *k+1* name tile *k*'s phase result in its [[ExplicitSuppliers]]. That restores the per-tile timing, at the price of coupling tiles that would otherwise be independent (invalidating tile *k* then invalidates every later tile).

## a dependency through an indirect property escapes the fence

A phase orders the items it can see as suppliers. A dependency that exists only through an indirect property -- most commonly an indirect [[StorageName]] such as

```
unit<uint32> WriteResults : nrofrows = 1
, StorageName = "='%LocalDataDir%/out/' + Start/Tile_name + '.dbf'";
```

-- is not visible to the scan that assigns items to phases, so such an item stays in front of the fence and its work is not held back by it. Add an explicit reference to the phase result in [[ExplicitSuppliers]] to make the dependency visible.

## example

```
container Results := PhaseContainer(Results0, 'Results for '+Context/ThisIterName+' are finished calculating');
```

![image](https://github.com/ObjectVision/GeoDMS/assets/48675272/d00d3ddf-4a99-45c2-952c-577653c5ab27)
