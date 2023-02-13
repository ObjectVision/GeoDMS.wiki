_[[Configuration examples]] In_Direct expression file/foldername_

The following example shows how to configure a direct or [[indirect expression]] to make a foldername, that can be used to read e.g. multiple files from a data source like the BAG. 

## configuration

<pre>
container in_direct_expressions
{
   parameter&lt;string&gt; date       := '2022';
   parameter&lt;bool&gt;   isDate2022 := date == '2022';

   parameter&lt;string&gt; folder_direct_expression   :=   isDate2022 ? '20220101' : '20230101';
   parameter&lt;string&gt; folder_indirect_expression := = isDate2022 ? '''20220101''' : '''20230101''';

   unit&lt;uint32&gt; bag_pand_direct_expression
   : StorageName = "= 'D:/SourceData/BAG20/snapshots/' + folder_direct_expression + '/pand.fss'"
   {
      attribute&lt;string&gt; identificatie;
   }
   unit&lt;uint32&gt; bag_pand_indirect_expression
   : StorageName = "= 'D:/SourceData/BAG20/snapshots/' + folder_indirect_expression + '/pand.fss'"
   {
      attribute&lt;string&gt; identificatie;
   }
}