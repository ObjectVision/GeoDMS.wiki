*[[Relational functions]] recollect_by_cond*

## syntax

1. recollect_by_cond(cond: D->Bool, values: S->V, fallbackValues: D->V): D->V
1. recollect_by_cond(cond: D->Bool, values: S->V, fallbackValue: ->V): D->V
1. recollect_by_cond(cond: D->Bool, values: S->V): D->V

## definition

recollect_by_cond results in an attribute of the domain of cond having values taken from the values argument where cond is true and using fallbackValue or fallbackValues where cond is false, or undefined when no fallbackValues are provided.