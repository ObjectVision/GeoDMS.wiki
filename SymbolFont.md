## own font

Windows [fonts](https://en.wikipedia.org/wiki/Computer_font) can be used to visualize [[point]] layers with symbols in a MapView. 

If no font is configured, the GeoDMS own font is used. This font is part of the GeoDMS installation.


_The font contains the following characters:_

![](images/dms_ttf.png)  

Use the SymbolIndex [[parameter]] to configure a character from this set, see the example:

### example character in font

```
parameter<int16> SymbolIndex := 35s, DialogType = "SymbolIndex"; // results in character 35, a house symbol.
```

## other fonts

Other fonts can be used as well. They need to be configured with the SymbolFont parameter, see example:

```
parameter<string> SymbolFont := 'Tahoma'   , DialogType = "SymbolFont";
parameter<string> SymbolFont := 'Wingdings', DialogType = "SymbolFont";
```

Use e.g. MsWord > Insert > Symbols to find the SymbolIndex for a specific character in the installed font.

## see also
* [[Point visualisation]]