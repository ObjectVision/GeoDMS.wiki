A `function` is a typed, reusable unit of model logic. Like a [[Template]], it packages calculation rules so the same logic can be applied to different [[arguments|Argument]]. Unlike a template, a function declares the [[value type|Value type]] and domain of every parameter and of its result, and is type-checked **once, at its definition** — not re-checked separately at each call site.

Because a function has a declared result type, an application `F(args)` is an [[expression|Expression]] of that type, and so it nests inside larger expressions like any [[operator or function|Operators and functions]] call.

## parameters — a typed telescope

The parameters follow the function name in parentheses, separated by semicolons. Each is an ordinary typed declaration, and together they form a *telescope*: a later parameter may refer to an earlier one. A domain parameter is a [[unit|Unit]]; an [[attribute|Attribute]] parameter names its domain in parentheses.

```
function CongestionRatio(
    unit<uint32>       Rd;
    attribute<float64> flow (Rd);
    attribute<float64> cap  (Rd))
```

Here `flow` and `cap` are attributes over the unit `Rd`, which is itself a parameter. The argument list at the call is matched against this telescope by position, and its length (arity) is checked at the call.

Declarations may also be written in `name: type` style, and several names may share a single type and calculation rule:

```
Rd: unit<uint32>;
c1, c2: parameter<float64> := 1.0;
```

Every name of such a declaration also gets its [[data block|Configuration Basics]], its properties and its `nrofrows`: after `a, b: attribute<int32> (D) : [1, 2, 3];` both `a` and `b` hold the three values.

## the result — after `->`

The result specification follows `->`. It gives an optional result name, the result type, and — after `:=` — a **result expression** that relates the result to the body:

```
-> attribute<float64> (Rd) := min_elem(raw, 1.0);
```

If a name is given it precedes the type; otherwise the synthesised result item is named `result`:

```
-> link_counts: attribute<uint32> (nw/nodeset) := pcount(nw/F1) + pcount(nw/F2);
```

## the body and the three forms

A function may carry an optional body block in braces, holding intermediate items. How the result expression relates to that body gives three forms.

**Form a** — the result expression is a plain name designating a body item (matched case-exactly, else case-insensitively-unique):

```
function CongestionRatio3(
    Rd: unit<uint32> { flow: attribute<float64>; cap: attribute<float64>; })
-> attribute<float64> (Rd) := Result
{
    attribute<float64> raw    (Rd) := Rd/flow / Rd/cap;
    attribute<float64> result (Rd) := min_elem(raw, 1.0);
}
```

**Form b** — the result expression *is* the calculation rule of the result, written over body items:

```
function CongestionRatio(
    unit<uint32> Rd; attribute<float64> flow (Rd); attribute<float64> cap (Rd))
-> attribute<float64> (Rd) := min_elem(raw, 1.0);
{
    attribute<float64> raw (Rd) := flow / cap;
}
```

**Form c** — expression-only, with no body block at all:

```
function CongestionRatio2(
    unit<uint32> Rd { attribute<float64> flow; attribute<float64> cap; })
-> attribute<float64> (Rd) := min_elem(Rd/flow / Rd/cap, 1.0);
```

## subitems of a typed result

Direct subitems declared beneath a typed result body item are retained when the function is
applied. This allows a function to return a fresh domain together with its
relations or other attributes:

```
function sorted_domain<V: any, D: domains>(attribute<V> value (D))
-> unit<D> := result
{
    attribute<D> permutation (D) := index(value);
    unit<D> result := unique(permutation)
    {
        attribute<D> org_rel := lookup(result/values, permutation);
    }
}
```

The caller receives both the fresh unit and `org_rel`:

```
unit<uint32> Sorted := sorted_domain(Source/value);
attribute<uint32> original_row (Sorted) := Sorted/org_rel;
```

This remains a value-returning function application: only the result item and its subitems are
materialized. Other intermediate body items are still retained only by `instantiate`.

## structured unit parameters

A `unit` parameter may carry a member block declaring the attributes the argument table must supply. This is a declared interface only: the body reaches the members *through* the parameter, as `Rd/flow`.

```
unit<uint32> Rd {
    attribute<float64> flow;
    attribute<float64> cap;
}
```

At the call the parameter binds by reference to the actual argument — the argument's data is not copied.

## scope — lexical from the definition site

Identifiers in a function's expressions resolve to what is visible at the **point of definition**, as everywhere else in the language. A body sees, in order:

1. the function's parameters,
2. its own body items (nearest enclosing body scope first),
3. [[containers|Container]] explicitly imported with a `using` clause,
4. the surrounding namespace of the definition — the definition parent and its ancestors, with their `using` directives — exactly as any ordinary calculation rule written at that spot would see them,
5. the auto-imported prelude of standard function definitions, as implicit outermost namespace.

So a unit, parameter or sibling function declared next to the function is simply visible in its body, without any import:

```
parameter<float64> outside := 42.0;

function F(unit<uint32> Rd; attribute<float64> x (Rd))
-> attribute<float64> (Rd) := x * outside;
```

What a function never sees is the **call site**. The only channel from the caller is the argument list, and argument expressions are resolved in the *caller's* scope. This call-site isolation is the crucial difference from a [[Template]], whose instantiated body also keeps names at the instantiation point reachable as a fallback.

## the `using` import clause

A `using` clause after the parameter list imports additional [[containers|Container]] into the function's scope; its paths are resolved at the definition site.

```
function Capped(
    unit<uint32>       Rd;
    attribute<float64> x (Rd))
,   using = shared
-> attribute<float64> (Rd) := min_elem(x, limit);
```

Here `limit` is found in the imported container `shared`.

## meta-reference parameters

A parameter declared with the `item` keyword is a *meta-reference* parameter: its argument binds as a raw item reference rather than as a computed value, so the body can read the argument item's own metadata. The built-in property accessors are defined this way:

```
function name(item t) -> parameter<string> := PropValue(t, 'name');
```

## applying a function

An application `F(args)` is an [[expression|Expression]] of the result type, and calls compose freely — a function may apply another in its result expression, and a top-level item may apply that function in turn:

```
function F(unit<uint32> Rd; attribute<float64> x (Rd)) -> attribute<float64> (Rd) := 2.0 * x;
function useF(unit<uint32> U; attribute<float64> y (U)) -> attribute<float64> (U) := F(U, y);

attribute<float64> c (Road) := useF(Road, Road/flow);
```

Where a function has a body block whose intermediate items you want to keep, `instantiate` lands the whole body as a [[container|Container]] and you reach the result through it:

```
container cr := instantiate CongestionRatio(Road, Road/flow, Road/cap);
attribute<float64> congestion (Road) := cr/result;
```

## repeating a step

A function body holds a fixed set of items, which the definition check sees. It therefore cannot contain a meta function such as [[for_each]], nor an [[indirect expression]]: GeoDMS refuses them with *'for_each_nedv': meta function call is not supported inside function bodies* and *leading-'=' string indirection is not supported inside function bodies*. So a function cannot apply a step a number of times that one of its parameters gives.

To repeat a step that is a function, unroll the chain where it is used: [[for_each_ne|for_each]] creates one instantiation of the step per iteration, each started from the result of the one before, and an indirect expression reaches the last one.

```
function Halve(unit<uint32> D; attribute<float64> v (D)) -> attribute<float64> (D) := r
{
    attribute<float64> r (D) := v * 0.5;
}

unit<uint32> iter := range(uint32, 0, nrIterations)
{
    attribute<string> name     := 'I' + string(id(.));
    attribute<string> PrevName := MakeDefined('Iters/' + name[sub_or_null(id(.), 1)] + '/r', 'v');
}
container Iters    := for_each_ne(iter/name, 'instantiate Halve(R, ' + iter/PrevName + ')');
container LastIter := = 'Iters/' + last(iter/name);
attribute<float64> result (R) := LastIter/r;
```

The [[convex hull example script|convex-hull-example-script]] repeats its step this way. The operators [[loop]] and [[iterate]] repeat a [[Template]].

## function versus template

A [[Template]] and a function both package reusable model logic, but differ in what is checked and when.

| aspect | template | function |
|---|---|---|
| parameters | untyped; the "first N subitems", matched by argument count | declared, named, typed telescope; arity checked at the call |
| checking | body checked per instantiation, at every call site | type-checked once, at the definition |
| composability | cannot be used as a sub-expression | `F(args)` is an expression of the result type, nestable |
| scope | definition scope first, with the instantiation site as fallback | lexical definition scope; the call site is never visible |
| [[for_each]] and [[indirect expression]]s in the body | allowed: the body is worked out per instantiation | refused: the body is fixed at the definition |
| result | some subitem, by convention; untyped | a typed, named result (default `result`) |

## see also

- [[Template]]
- [[Function-signature]]
- [[Type-alias]]
- [[Generic-function]]
- [[Anonymous-function]]
- [[Closure]]
- [[Variadic-parameters]]
- [[Map]]
- [[Operators and functions]]

## since version

20.9.0; the subitems of a typed result since 20.18.0, and the data block, properties and `nrofrows` for every name of a declaration with several names since 20.24.0.
