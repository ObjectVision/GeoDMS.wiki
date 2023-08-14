## own font

Windows fonts can be used to visualise point layers with symbols in a MapView. 

If no font is configured, the GeoDMS own font is used. This font is part of the GeoDMS installation.

The font contains the following characters:

[[images/dms_ttf.png]]  

Use the SymbolIndex parmeter to configure a character from this set, see the example:

### example character in font

<pre>
parameter&lt;int16&gt; SymbolIndex := 35s, DialogType = "<B>SymbolIndex</B>"; // results in character 35, a house symbol.
</pre>

## other fonts

Other fonts can be used as well. They need to be configured with the SymbolFont paremeter, see exanple:

<pre>
parameter<string>  SymbolFont       := 'GeoDMS Font' , DialogType = "SymbolFont";
</pre>