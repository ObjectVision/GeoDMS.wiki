When formatting a dms file, it is convenient, good, and consistent to use the same style. Therefore, we propose a few ground rules. First we name the ground rules and provide examples below.

1. Use indentations
2. After the first letter/word/text, only use spaces
3. Align attribute/parameters vertically
4. Align `:=` to improve readability and make a clean file
5. After the domain within brackets, add one space and then the `:=`
6. After defining a container or unit, start a new line, then the `{`, then a new line with an indentation to start the attributes.
7. Similarly, after the last attribute/parameter/container/unit, end it with a `}` with the same indentation as the opening `{`. 
8. If a full path is not needed, do not write it. If you have multiple instances where you need to use a long path, consider defining a helper container/unit to which you can refer.
9. Similarly, when using a relation which is defined multiple times, you can define it once and then refer to that.

Also take note of the [[naming conventions]]! 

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

