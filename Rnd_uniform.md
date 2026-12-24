*[[Miscellaneous functions]] rnd_uniform*

## syntax

- rnd_uniform(*seed*, *domainunit*, *valuesrange*)
- rnd_uniform(*seed*, *element_seed*, *valuesrange*)

## definition

rnd_uniform(*seed*, *domainunit*, *valuesrange*) results in a [[data item]] with **pseudo random values** and with the following [[arguments|argument]]:

- a random *seed* with a unique number; using the same random seed results in the same random values;
- the *domainunit* of the resulting data item;
- the *valuesrange* determines the range of possible values. Use the [[range]] function to configure this range.

rnd_uniform(*seed*, *element_seed*, *valuesrange*) takes an [[attribute]] with a second seed for each element instead of the *domainunit*. The result has the domain of *element_seed*, and the value of an element depends only on the *seed* and its own *element_seed*, not on its place in the domain.

## applies to

- [[parameter]] *seed* with uint32 [[value type]] 
- attribute *element_seed* with uint32 value type
- [[unit]] *domainunit* with value type from the group CanBeDomainUnit

## conditions

The [[values unit]] of the resulting data item and of the *valuesrange* argument must match.

The *valuesrange* must have a range with a lower bound that is smaller than its upper bound. A floating point unit without a configured range does not meet this condition.

## example

```
attribute <float32> rand (ADomain) := rnd_uniform(0, ADomain, range(float32, 0f, 1f));
```

| **rand**     |
|-------------:|
| **0.719643** |
| **0.781171** |
| **0.974884** |
| **0.446728** |
| **0.087888** |

*ADomain, nr of rows = 5*

## see also

- [[rnd_permutation]]