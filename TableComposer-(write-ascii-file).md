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
  attribute<string> body (context) := = 'concat(' + asList(
        'string(context/' + field/name + ')', ', ' + quote(fieldseparator) + ', '
     ) + ')';
 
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
-   The *body* attribute contains the actual primary data from the attributes to be exported, one string per element. The [[AsList]] function generates its expression, here `concat(string(context/id), ';', string(context/Dist))`: the values of the attributes, converted with `string`, joined by [[concat]] with the fieldseparator between them (in the example a semicolon). concat writes a missing value as an empty field, see Missing values below.
-   The *result* parameter combines the header, a new line and the body as a string parameter, separated by new lines. The StorageName and the StorageType properties are configured for the *result* parameter.

## Missing values

`string(x)` of a null value is null, and the [[concatenation]] of strings with + gives null for an element when one of its parts is null. [[AsList]] leaves null elements out. A row in which one field is missing would therefore disappear from the file, without a message, if *body* were built with + alone. [[concat]] writes a null part as nothing, so the row stays in the file with an empty field. With +, each field has to be wrapped in `MakeDefined(string(x), '')` for the same result.

## Writing the body in one step

GeoDMS calculates `asList(body, newline)` as [[concat_table]], because *body* is a concat: the text of the file is written from the attributes without first making the attribute *body* with the text of every row. In a version in which concat also accepts numbers (see the since version on the [[concat]] page), the `string()` per field can be left out, and concat_table can be called directly:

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
