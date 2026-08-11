*[[MetaScript functions]] DocStorageManagers*

## syntax

- DocStorageManagers()

## definition

DocStorageManagers() results in a container with a domain unit **StorageManagers** describing all [[storage managers|StorageManager]] registered in the running GeoDMS version.

## example

```
container StorageManagersInfo := DocStorageManagers();
parameter<uint32> nrStorageManagers := #StorageManagersInfo/StorageManagers;
```

## see also

- [[DocData]]
