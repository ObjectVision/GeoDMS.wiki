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
