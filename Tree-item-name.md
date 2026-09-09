## Syntax

[[tree item]] names

1.  may contain (alpha)numeric characters ```A..Z, a..z, 0..9, _(underscore, U+005F)```
2.  may not start with a numeric character
3.  UTF characters U+0080 and higher codes are also allowed, such as: €, °, ß, π, δ, Δ
    -   Mathematical characters are also allowed (with or without sub and superscripts), such as: σₓ, σᵧ, σₓᵧ, α, β, ŷ, ȳ, x̄, ∑
4.  The following characters cannot be used in tree item names:
    -   Characters with specific meaning in calculation rules, more specifically: all [[operators|Operator]] , `(` `)` and `[` `]` brackets, comma (U+002C), quotes, spaces (U+0020).
    -   Characters that have specific meaning in the GeoDms language, more specifically: `{`, `}`, `;`, and `"`
    -   Control characters (U+0000 .. U+001F)
5.  The following character is reserved for future use and should not be used in item names: `@` (U+0040)

## Case Sensitivity

[[Tree item]] names are case insensitive with regard to the UTF alphabetical characters below U+0080, thus `A` is identified with `a`, `B` with `b` , ... and `Z` with `z`. Other characters, such as from the Greek alphabet are case sensitive.

We advise to use upper or lowercase characters consistently in tree item names as we are preparing and planning to make tree item names and GeoDMS configurations case sensitive, possibly with a fallback option during a migration period.

### Case mix-up warnings

The GeoDMS keeps one case-folded table of names, shared by the engine, the standard prelude and your
configuration. The first spelling of a name that is read becomes the canonical one, and any later
spelling of that same name that differs only in case is reported in the [[event log|Eventlog]] as
*Depreciated mix-up of cases*. That row of the event log filter switches these off, as does the
`/CW` [[command line option|Command-line-options]] for a single run.

**Since GeoDMS 20.19.0 the engine's own names are canonically lower case**: `unit`, `value`, `item`,
`nrofrows`, and the [[value types|value type]] `bool`, `uint32`, `float32`, `void` and their siblings.
Writing them that way - which [[naming conventions]] already advised for keywords - reports nothing.

Before 20.19.0 the engine registered `Unit`, `Value` and `NrOfRows` in mixed case, and its own
shipped `RewriteExpr.lsp` and `prelude.dms` disagreed with the lower-case value types, so **every**
configuration was greeted with about a dozen of these warnings before it had done anything wrong.
A warning now means your configuration is inconsistent, not the engine.

What you may notice after upgrading: a configuration that writes `NrOfRows`, `Unit` or `Value` where
it was silent before now reports a case mix-up once for each such name. The spelling still works -
names remain case insensitive - but the lower-case form is the one the engine records, so it is the
one to migrate to.

**Since GeoDMS 20.20.0 the warning is raised wherever a name is resolved**, not only where a name is
first registered. Before that it was raised on the one path that adds a name to the table, which in
practice meant the names read while the configuration is parsed. A name that is only ever looked up -
one built at run time, one that arrives through an [[indirect expression]], a member named by data,
an item path resolved while a model runs - matched case insensitively and reported nothing,
however it was spelled. It is now reported as well, once for each name, at the first sighting that
differs from the recorded spelling.

What you may notice: a configuration that was clean can start reporting mix-ups, and the ones that
are new point at names that appear in expressions and in data rather than in declarations. Nothing
about how a name resolves has changed, only whether the difference is said out loud; the event log
filter and the `/CW` [[command line option|Command-line-options]] still switch the reports off.

### The canonical spelling is the one that gets written out

The recorded spelling is not only what the [[event log|Eventlog]] and the GUI show: it is the name
the engine **writes into exported data**. An [[attribute]] you named `Value` or `Attr` is emitted as
a column named `value` / `attr` - in a [[gdalwrite.vect]] CSV header, in a GeoPackage column, and in
the item paths of an `@statistics` page ([[User Guide GeoDMS Run]]).

Measured on the same three-column export, written by two builds of the same configuration:

| column as configured | written by 20.18.0 | written by 20.19.0 and later |
|---|---|---|
| `Woningen` (collides with nothing) | `Woningen` | `Woningen` |
| `Value` | `Value` | `value` |
| `Attr` | `Attr` | `attr` |

So a consumer that reads an exported file **by exact column name** - a pandas/geopandas
`df['Value']`, an ArcGIS or QGIS field mapping, a SQL query against a GeoPackage - can stop finding
its column after an upgrade to 20.19.0, even though nothing in the configuration changed. Only names
that case-fold onto one of the engine's own names are affected; every other name is written exactly
as configured. Reading is **not** affected: a source column spelled `Value` still binds to an
attribute declared `Value`, because field matching stays case insensitive.

If downstream consumers depend on the old spelling, rename the item to a name that does not collide
with an engine name (`Woningen`, `sel_value`, ...) rather than relying on its capitalisation, since
the case-folded table makes the engine's spelling win.

## Naming Conventions

For the naming of tree items see [[naming conventions]].

## Implementation in the GeoDMS

The checking of treeItem names is done by the functions `itemNameFirstChar_test` and `itemNameNextChar_test`, defined in
_%geodmsfolder%\rtc\dll\src\utl\Encodes.h_