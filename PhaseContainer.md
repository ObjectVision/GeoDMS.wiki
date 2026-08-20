*[[Miscellaneous functions]] PhaseContainer*

## syntax

- PhaseContainer(_container_, _string message_)

## description

PhaseContainer calculates all [[subitem]]s in the specified _[[container]]_ that are made available to consumers as subitems of the resulting container and posts the configured _string message_ in the EventLog when finished before any of the resulting subitems can be used. This forces the scheduler to first complete a set of calculations before commencing on a subsequent set.

Starting from version 14.4.0, any calculation task that is scheduled after the calculation of a fenced container will only start after the calculation of all fenced tasks is completed, thus enabling a modeller to synchronize memory-intensive sub-tasks and limit simultaneous memory allocation for such separated sub-tasks.

Note that this operator is especially effective when using it to denote a 'calculation block' of which all preparatory steps can be removed from memory when finished calculating. Then, only the result (in the PhaseContainer) is kept in memory and ready for use in the next step in the model.

If the message is all that is wanted and the serialisation is not, use [[CalcAndWrite]] instead: it posts the same kind of message when an item has finished calculating, without fencing anything.

## example

```
container Results := PhaseContainer(Results0, 'Results for '+Context/ThisIterName+' are finished calculating');
```

![image](https://github.com/ObjectVision/GeoDMS/assets/48675272/d00d3ddf-4a99-45c2-952c-577653c5ab27)