*[[Configuration examples]] TableComposer*

The TableComposer is a scriptblock using the [[Str StorageManager]] and a set of GeoDMS functions to **write** data to a delimited 
[[ASCII file|ASCII Files]].

The TableComposer is used to write data, use the [[TableChopper|TableChopper (read ascii file)]] to read data from delimited ASCII Files.

## example
1) container for exporting header with names and values in .csv file

```
container TableComposer
{
   // assume ExportDomain is a configured domain unit with two attributes as subitems: id & dist
  unit<uint32> context := ExportDomain; 
  parameter<string> fieldlist      := 'id;Dist';
  parameter<string> fieldseparator := ';';
  parameter<string> filename       := '%LocalDataProjDir%/dist.csv';

  unit<uint32> field := range(uint32, 0,strcount(fieldlist, ';') +1)
  {
      attribute<string> name := ReadArray(FieldList, ., string, 0);
  }

  parameter<string> newline := '\n';
  parameter<string> header  := FieldList;
  attribute<string> body (context) := = asList(
        'MakeDefined(string(context/' + field/name + '), ' + quote('') + ')', ' + '+quote(fieldseparator)+' + '
     );
 
  parameter<string> result := header + newline + asList(body, newline)
  ,  StorageName = "= filename"
  ,  StorageType = "str";
}
```

2) template for exporting header with names and metric and values in .csv file

```
 template TableComposerWithMetric
 {
    // begin case parameters ;
    unit<uint32> table;
    parameter<string> fieldlist;
    parameter<string> filename;
     // end case parameters ;

     container impl: isHidden = "True"
     {
         unit<uint32> field := range(uint32,0,strcount(fieldlist,';')+1)
         {
            attribute<string> FieldDescr  := ReadArray(fieldlist,.,string,0);
            attribute<uint32> SepPos      := strpos(FieldDescr, ':');
            attribute<string> name        := IsDefined(SepPos) ? substr(FieldDescr, 0, SepPos): FieldDescr;
            attribute<string> NameInTable 
               := IsDefined(SepPos) ? substr(FieldDescr, SepPos+1, strlen(FieldDescr)) : FieldDescr;
            attribute<string> metric      :=  
               ='union_data(.,'+
                    asList('+PropValue(ValuesUnit(table/'+impl/Field/NameInTable+'),'+quote('metric') + ')', ',') +
                ')';
           }
        }
        parameter<string> header 
           := asList(quote(impl/Field/name +(impl/field/metric == '' ? '' : ' [' + impl/Field/metric +']')), ';');

        parameter<string> body_expr    
           := asList('AsExprList(table/' + impl/field/NameInTable + ', id(table))',' + '';'' + ');
        attribute<string> body (table) := = body_expr;
        parameter<string> result := header + '\n' + asList(body+'\n', '')
        , StorageName  = "=filename"
        , StorageType  = "str";
 }
```

## Explanation

-   The *context* [[unit]] refers to the configured [[domain unit]] *ExportDomain*. All [[attributes|attribute]] to be exported need to be configured as direct [[subitems|subitem]] of this domain unit.
-   The *fieldlist* parameter configures the names of the attributes to be exported, semicolon delimited.
-   The *fieldseparator* parameter configures the separator used in the ASCII file between the fields. In most cases the semicolon is used.
-   The *filename* parameter configures the file name to be exported. In the example a [[placeholder|Folders and Placeholders]] for the file path is used.

When the TableComposer is used as a template to write multiple files, these first three items are often used as [[case parameters|case parameter]].

-   The *field* unit is the domain unit of the set of fields to be exported. In this example the [[cardinality]] of this domain is two, derived from the number of  semicolons in the fieldlist string value. 
The field unit has one subitem: the *name* of the field (in this example: *id* and *Dist*). These names are read with the [[ReadArray]] function from the fieldlist string value.
-   A parameter newline is configured with as [[expression]] : \n. This code indicates a new line character and is used to split the contents of the resulting file over multiple lines.
-   The *header* parameter refers to the fieldlist parameter.
-   The *body* attribute contains the actual primary data from the attributes to be exported, one string per element. The [[AsList]] function generates its expression: the values of the attributes, converted with `string`, and concatenated with the fieldseparator between them (in the example a semicolon). [[MakeDefined]] turns a missing value into an empty field, see Missing values below.
-   The *result* parameter combines the header, a new line and the body as a string parameter, separated by new lines. The StorageName and the StorageType properties are configured for the *result* parameter.

## Missing values

The [[concatenation]] of strings with + gives null for an element when one of its parts is null, and `string(x)` of a null value is null. [[AsList]] leaves null elements out. A row in which one field is missing therefore disappears from the file, without a message, when *body* is built with + alone. Wrapping each field in `MakeDefined(string(x), '')`, as in the example, writes an empty field instead and keeps the row.

The function `concat(a, b, ...)` follows the same rule: it concatenates any number of strings and treats a null part as an empty string. The generated expression of *body* then reads `concat(string(context/id), ';', string(context/Dist))`.

## concat and concat_table as operators

In GeoDMS 20.32.0, which is still to come, `concat` becomes an operator that writes each row in one pass, instead of a column per + in between. Its arguments may then also be numbers, booleans and points, written as `string(x)` writes them, so a row needs no `string()` per field. A new operator `concat_table(a, b, ..., separator)` gives the text of `asList(concat(a, b, ...), separator)` without the attribute of rows in between, and GeoDMS rewrites `asList(concat(a, b, ...), separator)` into it, also when `asList` reads an attribute whose calculation rule is the `concat`. A configuration that builds *body* with `concat` over strings, as above, therefore works in older versions and gets `concat_table` in 20.32.0. With numbers as arguments, which older versions do not accept, the example reads:

```
  parameter<string> body := ='concat_table(' + asList('context/' + field/name, ', ' + quote(fieldseparator) + ', ') + ', newline)';
  parameter<string> result := header + newline + body
  ,  StorageName = "= filename"
  ,  StorageType = "str";
```

## Optional extra lines
Other [[properties|property]] can also be exported to the delimited ASCII file. The example shows how to add an extra line between the header and the body with the [[metric]] of the attributes to be exported.

```
parameter<string> metric := = asList(
       quote('[')+'+PropValue(
         ValuesUnit(context/' + field/name +')
         ,' + quote('metric') + '
      ) + ' + quote(']' )
      , '+' + quote(fieldseparator) + '+' 
   );
```

This parameter results in the metric of each exported attribute between square brackets, separated by the fieldseparator parameter.

To add this parameter to the resulting file, replace the configuration of the resulting parameter result by:

```
parameter<string> result := header + newline + metric + newline + asList(body, newline)
,  StorageName = "=FileName"
,  StorageType = "str";
```
