*[[Miscellaneous functions]] FenceContainer*

## syntax

- FenceContainer(container, string message)

## definition

FenceContainer calculates all sub-items in the specified container that are made available to consumers as sub-items of the resulting container and posts the message in the EventLog when finished before any of the resulting sub-items can be used, thus enforcing the scheduler to first complete a set of calculations before commencing on a subsequent set. 

Starting from version 14.4.0, any calculation task that is scheduled after the calculation of a fenced container will only start after the calculation of all fenced tasks will be completed thus enabling a modeller to synchronize memory intensive sub-tasks and limit simultaneous memory allocation for such separated sub-tasks.

## description



## example

```
container Results := FenceContainer(Results0, 'Results '+Context/ThisIterName+' finished calculating');
```

![image](https://github.com/ObjectVision/GeoDMS/assets/48675272/d00d3ddf-4a99-45c2-952c-577653c5ab27)
