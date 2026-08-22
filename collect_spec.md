*[[Relational functions]] collect_spec*

## syntax

- collect_spec(*spec*, *tree_item*, *selection domain unit*, *org_rel or condition*)

## definition

collect_spec(*spec*, ...) collects the [[subitems|subitem]] of *tree_item* onto the *selection domain
unit*, configured by the *spec* [[argument]] instead of by the function name. It is the
[[collect_attr_by_org_rel]] / [[collect_attr_by_cond]] pair with its choices made explicit, plus the
collection scopes that have no named form.

The *spec* is a string of `;`-separated words; order does not matter.

| word | meaning |
|---|---|
| `by_org_rel` | the 4th argument is an *org_rel* [[relation]], used in a [[lookup]] |
| `by_cond` | the 4th argument is a condition, used in a [[collect_by_cond]] |
| `ref` | also collect through the **referred-item chain** |
| `sub` | also collect from **sub-containers**, mirroring them in the result |

One of `by_org_rel` / `by_cond` is **required**: the last argument is read as one or the other, and
guessing would silently produce a different result. An unknown word is reported where the item is
defined.

## equivalences

| named function | collect_spec |
|---|---|
| [[collect_attr_by_org_rel]] | `collect_spec('by_org_rel', C, dom, org_rel)` |
| [[collect_attr_by_cond]] | `collect_spec('by_cond', C, dom, cond)` |

Prefer the named function when one exists; reach for collect_spec when you need `ref` or `sub`.

## example

```
unit<uint32> Stops := Network/Stops;          // a reference: no sub-items of its own

container attrs := collect_spec('by_org_rel;ref', Stops, Selection, Selection/org_rel);
```

Without `ref`, *Stops* has nothing to collect and the call only warns. `ref` reaches the attributes
of *Network/Stops* through the reference — the same chain that makes `Stops/name` resolve.

`ref` and `sub` mean exactly what they mean for [[select_spec]]; see that page for the shadowing rule
and for how `sub` mirrors a sub-container into the result.

## applies to

- *spec* a [[parameter]] of [[value type]] string; usually a literal
- *tree_item* can be any [[tree item]], but usually a [[unit]] or [[container]]
- *selection domain unit* a [[unit]] with a [[value type]] of the group CanbeDomainUnit
- *org_rel* a [[relation]] from the *selection domain unit* toward the domain of the collected
  attributes; *condition* a boolean attribute on that domain

## since version

20.17.0

## see also

- [[select_spec]]
- [[collect_attr_by_org_rel]]
- [[collect_attr_by_cond]]
