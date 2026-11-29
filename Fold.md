*[[higher-order functions|Operators and functions]] fold combinator*

## syntax

-   fold(*domain*, *step*, *initial state*)
-   fold(*domain*, *F*(*a*, `_`, `_`), *initial state*)
-   instantiate fold(*domain*, *step*, *initial state*)

## definition

fold(*domain*, *step*, *initial state*) applies the [[function|Function-definition]] *step* once for each element of the [[unit]] *domain*, in the order of the elements. Each application takes an element of *domain* and a state, and returns the next state. The first application takes *initial state*, each next one the state that the application before it returned, and fold yields the state that the last application returns. A *domain* without elements yields *initial state*.

```
unit<uint32> D : nrofrows = 5;

function AddElem(parameter<D> e; parameter<uint32> acc) -> parameter<uint32> := acc + uint32(e);

parameter<uint32> total := fold(D, AddElem, 0u); // 0 + 1 + 2 + 3 + 4 = 10
```

The step has two parameters. The first takes the element, a [[parameter]] with *domain* as its values unit; the step may also declare it with the value type of *domain*, such as `parameter<uint32>` for a `unit<uint32>`, which a step that is used with more than one domain has to do. The second takes the state. The result of the step must fit its second parameter, since the next application takes it as its state. A step that does not need the element still declares the parameter.

The state can be a [[parameter]], an [[attribute]] or a [[unit]] with [[subitems|subitem]]. When the state is a unit, fold yields a unit with the subitems that the step declares for its result, and an item defined by fold gets those subitems:

```
unit<uint32> Vals : nrofrows = 5
{
    attribute<float64> v : [5, 3, 8, 1, 4];
}

function DropMax(parameter<uint32> e; unit<uint32> s { attribute<float64> v; }) -> unit<uint32> := kept
{
    unit<uint32> kept := select_with_org_rel(s/v < max(s/v))
    {
        attribute<float64> v := s/v[kept/org_rel];
    }
}

unit<uint32> Twice : nrofrows = 2;
unit<uint32> left := fold(Twice, DropMax, Vals); // the rows of Vals without its two largest values: left/v is [3, 1, 4]
```

A body item that fold defines, in the body of a function, has those subitems as well, also when the function is applied as a value, and a function defined inside that function reads them as `st/v`, where `st` is the body item; see the section scope of [[Function-definition]] for an example.

### the number of applications

At meta-information time, when GeoDMS determines the item that fold defines and before any data is calculated, fold calculates *domain*, and with it the parameters that its number of elements depends on, and expands into one application of *step* per element; the data of the applications is calculated after that, as for any other expression. fold makes no item per application: the item that fold defines holds the final state. To view the intermediate states, write `instantiate fold(...)` (see below). *domain* may be a parameter of the function in which fold is used, so the number of applications can be an argument:

```
function Halve(unit<uint32> dom; parameter<uint32> i; attribute<float64> x (dom)) -> attribute<float64> (dom) := x * 0.5;
function HalveN(unit<uint32> dom; unit<uint32> iterations; attribute<float64> x (dom)) -> attribute<float64> (dom) := fold(iterations, Halve(dom, _, _), x);
```

The definition check of a function does not know how many elements *domain* will have. It checks the types of the step twice, first for *initial state* and then for the state that the step returns, so a step whose result does not fit its own input is reported when the function is defined. This holds for a function and for a partial application of one, as in HalveN above. A step that holds [[variants|Generic-function]], or a partial application of such a function, is not checked there, because which variant applies depends on the types at the application (see below).

### partial application

When the step needs more arguments than the element and the state, fix them with a partial application that leaves exactly two `_` holes, the first for the element and the second for the state:

```
function AddScaled(parameter<uint32> factor; parameter<uint32> e; parameter<uint32> acc) -> parameter<uint32> := acc + factor * uint32(e);

parameter<uint32> total2 := fold(D, AddScaled(2u, _, _), 0u); // 2 * (0 + 1 + 2 + 3 + 4) = 20
```

A step with another number of open parameters is refused. The function that is partially applied may hold variants; the variant is then chosen on the arguments that the partial application gives together with the element and the state (see below).

### a step with variants

The step may be a function that holds [[variants|Generic-function]], or a partial application of one. fold chooses the variant once, for the first application, on the value types of an element of *domain*, of *initial state* and of the arguments that a partial application gives, and every application uses that variant:

```
function AddV
{
    variant u32(parameter<uint32> k; parameter<uint32> acc) -> parameter<uint32> := acc + k + 1u;
    variant f64(parameter<uint32> k; parameter<float64> acc) -> parameter<float64> := acc + float64(k) + 1.0;
}

unit<uint32> D3 : nrofrows = 3;

parameter<uint32>  total_u32 := fold(D3, AddV, 0u);  // the variant u32; the states are 0, 1, 3 and 6, so total_u32 is 6
parameter<float64> total_f64 := fold(D3, AddV, 0.0); // the variant f64, with the same states: total_f64 is 6.0
```

fold does not switch variants on the way. When the state that a step returns would choose another variant, or none, fold reports an error that names the chosen variant and the value type of that state. When no variant matches the first application, or two match and neither is more specific, fold reports that with the value type of *initial state*. The chosen variant gets the definition check of a function when it is chosen.

### instantiate fold

`container trace := instantiate fold(domain, step, initial state)` makes an item for each element of *domain*: `step0`, `step1`, ..., each holding the state after the step for that element, and `result`, the final state. With an empty *domain* there is only `result`, which is then *initial state*. When the state is a [[unit]], each step item is a unit with the subitems of that state, and an [[attribute]] among them has that step item as its domain, so `trace/step1/v` can be shown in a table of `trace/step1`.

```
container trace := instantiate fold(Twice, DropMax, Vals); // trace/step0/v is [5, 3, 1, 4], trace/step1/v and trace/result/v are [3, 1, 4]
```

The items exist only where there is an item to hold them: a container in the configuration, or a container in the body of a function that is copied with `instantiate F(args)`. In such a copy every parameter of the function has its argument, so *domain* may depend on an argument, as in this function, where `instantiate HalveTrace(Vals, Twice, Vals/v)` gives the copy a trace with two steps:

```
function HalveTrace(unit<uint32> dom; unit<uint32> iterations; attribute<float64> x (dom)) -> attribute<float64> (dom) := x
{
    container trace := instantiate fold(iterations, Halve(dom, _, _), x);
}
```

When a function is applied as a value, as in `HalveResult(Vals, Twice, Vals/v)`, its body items are not made, but its result can still refer to the states, as `trace/result` and as a step such as `trace/step0`, and, with a unit state as in the DropMax example above, to their [[subitems|subitem]], such as `trace/result/v`.

```
function HalveResult(unit<uint32> dom; unit<uint32> iterations; attribute<float64> x (dom)) -> attribute<float64> (dom) := trace/result
{
    container trace := instantiate fold(iterations, Halve(dom, _, _), x);
}
```

How many steps there are is known only at the meta-information time of the item that applies the function, so a step that the fold does not reach, such as `trace/step2` with two steps, is reported then and not when the function is defined. `trace` itself has no value: `x + trace` is an error.

## applies to

-   *domain*: a [[unit]] with one dimension and an integer value type, such as `unit<uint32>`. A number is not accepted: write a unit with that number of elements, for instance `range(uint32, 0, n)`.
-   *step*: a [[function|Function-definition]] of two parameters, a function whose [[variants|Generic-function]] each take two parameters, or a partial application with two `_` holes of any function, with or without variants.
-   *initial state*: a [[parameter]], an [[attribute]] or a [[unit]], not a function.

## example

The [[convex hull example script|convex-hull-example-script]] repeats its step DropReflexCorners with [[fold_c]], until the step drops no more points. With fold, the same step is repeated a fixed number of times:

```
function ConvexHull(
    unit<fpoint> crd;
    unit<uint32> domain;
    unit<uint32> iterations;
    unit<uint32> seq { attribute<crd> point; attribute<domain> sequence_rel; }
)
-> attribute<crd> (domain, poly) := ClosedRings(crd, domain, fold(iterations, DropReflexCorners(crd, domain, _, _), seq));
```

DropReflexCorners drops the corners where a ring turns inward; fold applies it once for each element of iterations, each time to the points that the application before it kept. When a ring needs more steps than iterations has elements, the ring that fold returns is not convex, and nothing reports that; fold_c, with a condition that tests whether the step still drops a point, stops when the hull is reached.

## see also

- [[fold_c]], which applies the step while a condition holds
- [[Function-definition]] (repeating a step)
- [[Map]]
- [[Closure]]
- [[loop]] and [[iterate]], which repeat a [[Template]]

## since version

20.29.0; a partial application of a function that holds variants as the step since 20.30.0
