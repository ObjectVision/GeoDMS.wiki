*[[Miscellaneous functions]] FenceContainer*

## syntax

- FenceContainer(container, string message)

## definition

FenceContainer calculates all subitems in a specified container and posts a prescribed message in the EventLog when finished. 

## description



## example

```
container Results := FenceContainer(Results0, 'Results '+Context/ThisIterName+' finished calculating');
```

![image](https://github.com/ObjectVision/GeoDMS/assets/48675272/d00d3ddf-4a99-45c2-952c-577653c5ab27)
