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