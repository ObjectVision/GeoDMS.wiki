The DisableStorage [[property]] can be configured to **True**, indicating a [[data item]] will not be read from or written to the configured storage.

The DisableStorage is usually configured for calculated data items, not to be stored, but configured in a [[container]] for which a storage is configured.

The default value for this property is: **False**

## on a case parameter of a template

A case parameter of a [[template]] can carry the property, and the instantiated parameter carries it too, so that the parameter takes no part in a storage of an ancestor of the instance. The other properties of a case parameter come from the argument it is instantiated with.

## below an MMD storage holder

An [[MMD]] storage treats everything below its holder as part of the store, so an item with `DisableStorage = "True"` below a holder that is being written makes the write fail, naming the item. See [[MMD]] for what to do instead.

## since version

The property on an instantiated case parameter since 20.19.3
