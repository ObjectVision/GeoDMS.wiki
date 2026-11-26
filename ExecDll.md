*[[File, Folder and Read functions]] exec(ute)Dll*

> GeoDMS has no operator execDll: the name does not appear in the operator registry. The description below is kept for reference only.

## syntax

- execDll(*dll*, *function*)

## definition

execDll(*dll*, *function*) **executes the *function* in the *dll***.

## applies to

- dll and function with string [[value type]]

## example

```
container execDll := execDll('C:/dev/bin/accessrun.dll','RunProcAndWait')
```

## see also

- [[exec]]
- [[exec_ec]]