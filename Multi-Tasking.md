*[[Recent Developments]]: Multi Tasking (also known as Parallel Processing, PP1/PP2)*

Multiple improvements, including solving potential dead-locks, have been made to the [Multi Tasking](https://en.wikipedia.org/wiki/Multithreading_(computer_architecture)) (MT2) functionality. This allows the GeoDMS to perform multiple calculation steps simultaneously.

Since version 7.174 we advise to enable all Multi Tasking options (default setting since 7.196 when installing the GeoDMS).
 
If your local machine encounters memory issues or non-reproducible errors, try to disable the MT2 option.

The option can be set from the Tools > Options > Advanced dialog (it is possible to overrule the default setting with a batch parameter).

## related issues

-   [issue 1021](http://mantis.objectvision.nl/view.php?id=1021)