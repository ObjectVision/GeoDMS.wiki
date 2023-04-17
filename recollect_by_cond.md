*[[Relational functions]] recollect_by_cond*

## syntax

1. recollect_by_cond(condition: D->Bool, values: S->V, fallbackValues: D->V)
1. recollect_by_cond(condition: D->Bool, values: S->V, fallbackValue: ->V)
1. recollect_by_cond(condition: D->Bool, values: S->V)

## definition

recollect_by_cond results in an attribute D->V having values taken from the values argument where condition is true and using fallbackValue or fallbackValues where condition is false, or undefined when no fallbackValues are provided.