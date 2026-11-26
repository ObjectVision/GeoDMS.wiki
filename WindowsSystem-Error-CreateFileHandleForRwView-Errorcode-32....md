If another instance of the GeoDMS (GUI or batch) for the same project is already running, an error like the following is generated:

```
System Error: CreateFileHandleForRwView(<file>):
ErrorCode 32: The process cannot access the file because it is being used by another process.
```

![](images/Geodms_know_issue_running_instance.png)

The running instance keeps files it writes to locked; this locking results in the presented error.

## solution

Do not run the same project twice, wait until the first instance has finished before rerunning.