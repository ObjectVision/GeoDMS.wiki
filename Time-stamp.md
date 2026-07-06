If you would like to add a time stamp, one could combine the [[expand]] function with a [[placeholder|Folders-and-Placeholders]]:

```
parameter<string> Timestamp := expand(., '%DateTime%');
```