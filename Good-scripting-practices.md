When formatting a DMS file, it is both convenient and good practice to follow a consistent style. To achieve this, we propose a few ground rules. These are listed below, followed by an example.

1. Use consistent indentation.
2. After the first letter/word/text element, use spaces (not tabs) for alignment.
3. Align attributes and parameters vertically to improve readability.
4. Align `:=` operators so they form a clean vertical column.
5. After the domain (inside brackets), add only one space before the `:=`.
6. After defining a container or unit, place a newline, then the `{` on its own line, followed by the attributes on indented lines.
7. After the last attribute/parameter/container/unit, close with a `}` using the same indentation as the opening `{`.
8. If a full path is not needed, omit it. When a long path is used multiple times, define a helper container/unit and refer to that instead.
9. When using a relation multiple times, define it once and reference it rather than repeating it.
10. When using a for_each statement, place the `:=` after the container name. Then start a new line with `for_each_nedv(`, listing each argument on a separate line, starting each with a comma.


Also, make sure to follow the [[naming conventions]].

Examples:

```
unit<uint32> SomeUnit := SomeOtherUnit
{
	attribute<rdc_meter> geometry (poly) := SomeOtherUnit/geometry;
	attribute<string>    name            := SomeOtherUnit/name;
	attribute<bool>      IsHard          := SomeOtherUnit/IsHard;
	attribute<.>         per_rdc_25m     := poly2grid(geometry, rdc_25m);
	attribute<bool>      IsHard_25m      := IsHard[per_rdc_25m];
}
```


```
container Zichtjaren := 
	for_each_ne(
		Time/Zichtjaar/name
		,'Templates/Allocatie/Zichtjaar_T('
			+quote(Time/Zichtjaar/name)+
			','+Time/Zichtjaar/PrevState+
			',Impl'
		')'
	), Descr = "Via dit template wordt het daadwerkelijke allocatie proces per zichtjaar aangeroepen.";
```
