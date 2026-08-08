*[[File, Folder and Read functions]] exec(ute)*

> **REMOVED**: this operator is no longer present in GeoDMS 20.x (it does not appear in the operator registry anymore).

## syntax

- exec(*command*)

Note: this function is withdrawn since GeoDms 18.0.0. Use the exec_ec function and check its resulting error code at the point of usage of the result that the command is supposed to generate.

## definition

exec(*command*) **executes** the *command* [[argument]].

If the results of the exec command (for instance a list of files to be imported) are used further in the process, use the [[exec_ec]] function to make sure the command is executed or an error code is generated.

## applies to

- *command* with string [[value type]]

## example

```
container calc := exec('calc.exe');
```

result: runs the Windows calculator

## see also

- [[exec_ec]]
- [[execDll]]