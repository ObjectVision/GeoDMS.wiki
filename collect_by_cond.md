*[[Relational functions]] collect_by_cond*

## syntax

- collect_by_cond(*selection domain unit*, *condition*, *attribute*)

## definition

collect_by_cond(*selection domain unit*, *condition*, *attribute*) results in a **the values of [[attribute]] *attribute*, with the *selection domain unit* as [[domain unit]], for which the values of the *condition* [[argument]] are true**.
 

## applies to
* *selection domain unit*: a [unit](https://github.com/ObjectVision/GeoDMS/wiki/Unit) with [value type](https://github.com/ObjectVision/GeoDMS/wiki/Value-type) of the group CanbeDomainUnit
* *condition*: must be a boolean attribute or subexpression resulting in boolean values.
* *attribute*: can be any [[attribute]] of the same domain unit as the condition [[argument]] 

## since version
8.8.0

## example



## see also

- [[collect_attr_by_org_rel]]
- [[collect_attr_by_cond]]
