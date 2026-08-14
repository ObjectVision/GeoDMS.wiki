In modelling, especially when complexity rises, errors are easily made.

The GeoDMS contains ways of assisting modellers in tracking down and solving errors, think for instance of [[unit metric consistency]].

Another useful feature is the configuration of integrity checks for [[data items|data item]].

An IntegrityCheck is used to check if an (intermediate) result meets certain requirements, for instance that all values need to be within a certain range or that no missing data may occur.

If an IntegrityCheck fails, the data of the resulting items can usually still be requested in a table view, in order to find out what is wrong. The data can not be exported.

## a check guards everything below it

**Since GeoDMS 20.14.0** an IntegrityCheck on a [[container]] or [[unit|domain unit]] guards **every item underneath it**: requesting a nested item evaluates the checks of that item and of all its ancestors, and a failing check fails the request.

Before 20.14.0 a check only fired when the checked item itself was requested. Asking for a nested item skipped it, so a container's check could sit in a configuration for years without ever being evaluated — including the `GeoDmsVersion()` guard below, which is usually written precisely so that *nothing* in the configuration is computed by an older version.

Configurations that relied on the old silence now report the failure. That is the point of the change, but it does mean a check which was never evaluated before can surface on the first run after upgrading.

The checks travel with the calculation rather than beside it: an ancestor's condition is folded into the calculation of the items below it, so it is scheduled and computed like any other supplier, once, and its verdict reaches every consumer of the guarded item.

If you write an expression in the IntegrityCheck, you can use 'this' to refer to itself. This is preferred. 

```
container ReadOpbrengsten_perOP  := 
	for_each_neidv(OP/name
		, 'ReadOpbrengsten_perOP_UNCHECKED/'+OP/name
		, '(all(IsNull(this)))'
		, AdminDomain
		, EUR
	);
```


## examples

### No missing data

```
attribute<city> city_rel (neighborhood) := rlookup(city_code, regions/city/city_code)
, IntegrityCheck = "isDefined(city_rel)";
```

The [[attribute]] uses the [[rlookup]] function to find the [[relation]] to the regions/city [[domain unit]].<BR> 
The configured IntegrityCheck checks if for each neighborhood a city is found.

In such an IntegrityCheck it is allowed to refer to the item for which the IntegrityCheck is configured, the GeoDMS has a workaround to work with such self references.

### Recent version

```
container root: IntegrityCheck = "GeoDmsVersion() >= 7.123"
```

This IntegrityCheck at the root container of the configuration checks if the configuration is opened in a GeoDMS version 7.123 or later.

Since 20.14.0 this guard actually protects the whole configuration: every item under the root carries it, so an older version is refused whatever item is requested. Before 20.14.0 it only fired when the root container itself was requested, which a model run never does.

## not on an item stored in an MMD

An IntegrityCheck can **not** be configured on an item that is written to an [[MMD]] storage: writing such an item is refused, naming the storage holder to configure the check on instead. See [[MMD]] for what the storage records about the units its attributes refer to.

## see also

- an integrity check can also be used in a [[for_each]] loop.