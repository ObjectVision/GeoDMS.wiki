## GML polygon

This example shows how polygon data can be read and processed from a [https://en.wikipedia.org/wiki/Geography_Markup_Language GML] data source. The example reads and processes pand geometries from the [[Basis Registratie Adressen en Gebouwen, BAG|BAG]].

We advice to put the templates in a separate configuration file.

<pre>
container pand
{
attribute<string> FileName(File):
   ['9999PND08012016-000001.xml','9999PND008012016-000003.xml'];
attribute<String> XmlData (File)
:   StorageType = "strfiles"
,   StorageName = "%SourceDataDir%/BAG";

container ParsedXML  := parse_xml(XmlData, scheme);
container geoBuilder := ProcessGmlPolygon(ParsedXML/bag_LVC_pand,false);

template scheme
{
  unit&lt;uint32> bag_LVC_pand 
  {
     attribute<string> bag_LVC_identificatie;

     unit<uint32> gml_Polygon 
     {
        unit<uint32> gml_posList
        {
           attribute<string> srsDimension;
           attribute<string> count;
        }
     }
     unit<uint32> gml_Interior 
     {
        unit<uint32> gml_posList
        {
           attribute<string> srsDimension;
           attribute<string> count;
        }
     }
 }
}
<I>// templates for processing polygon geometries</I>
template ProcessGmlPolygon
{
<I>// begin case parameters</I>
unit<uint32>    gmlContext;
parameter<bool> hasMultiplePolygons;
<I>// end case parameters</I>

container impl := ProcessGmlPolygonImpl(gmlContext/gml_Polygon);
parameter<string> geometry_expr:= hasMultiplePolygons
   ?   'templates/optimized_union(
           impl/gmlPolygon
         , gmlContext
         , impl/Polygon/result
         , impl/gmlPolygon/Parent_rel
       )'
   :   'templates/one2one_union(
          impl/gmlPolygon
        , gmlContext
        , impl/Polygon/result
        , impl/gmlPolygon/Parent_rel
       )';
container geometry := = geometry_expr;
attribute<rdc_mm> result (gmlContext, polygon) := geometry/result;
}

template ProcessGmlPolygonImpl
{
<I>// begin case parameters</I>
unit<uint32> gmlPolygon;
<I>// end case parameters</I>

container Exterior := ProcessLinearRing(gmlPolygon, true);
container Interior := ProcessLinearRing(gmlPolygon/gml_Interior, false);
container Polygon  := ProcessPolygon(
   gmlPolygon,              Exterior/geometry_mm, 
   gmlPolygon/gml_Interior, Interior/geometry_mm,
   gmlPolygon/gml_Interior/Parent_rel
   );
}

template ProcessLinearRing
{
<I>// begin case parameters </I>
unit<uint32> parsedXMLsrc;
parameter<bool> isExt; // exterior
<I>// end case parameters </I>

container impl 
{
   container posList := ProcessPosList(parsedXMLsrc/gml_posList, isExt);
   container union   := one2one_union(
       parsedXMLsrc/gml_posList
     , parsedXMLsrc
     , posList/result
     , parsedXMLsrc/gml_posList/Parent_rel
     );
 }
 attribute<rdc_mm> geometry_mm(poly,parsedXMLsrc) := impl/union/result;
}

template ProcessPosList
{
<I>// begin case parameters </I>
unit<uint32> posList;
parameter<bool> isExterior;
<I>// end case parameters </I>

unit<uint32> impl := posList
{
   attribute<string>  values := _ValuesTable/Values[value_rel];
   attribute<string>  str_sequence := 
      '{'+string(uint32(count) * uint32(srsDimension)) +':'+ values +'}'
   ,  IntegrityCheck = "srsDimension == '2' || srsDimension == '3'";
   attribute<Float64> f64_sequence(poly) := Float64Seq(str_sequence);

   unit<uint32> posListunit := range(uint32, 0, #posList)
   {
      attribute<uint32> nrCoordPerPoint := 
         union_data(posListunit, uint32(srsDimension));
   }
   unit<uint32> coordinates := 
      sequence2points(union_data(posListunit, f64_sequence));

   unit<uint32> p := 
      subset(
               coordinates/ordinal 
             % posListunit/nrCoordPerPoint[coordinates/SequenceNr] == 0
            )
   {
      attribute<float64>      x    := coordinates/point[nr_OrgEntity  ];
      attribute<float64>      y    := coordinates/point[nr_OrgEntity+1];
      attribute<rdc_mm>       p_mm := 
         point(Round(y * 1000.0), Round(x * 1000.0), rdc_mm);
      attribute<posListunit>  s    := 
         coordinates/SequenceNr[nr_OrgEntity];
      attribute<uint32>       fo   := 
           coordinates/ordinal[nr_OrgEntity]
         / posListunit/nrCoordPerPoint[s];
      attribute<uint32>       ro   := 
         pcount(s)[s]- fo - 1;
   }
   attribute<rdc_mm> geometry_mm (poly) := 
      union_data(
                  posList
                , points2sequence_pso(
                      p/p_mm, p/s
                    , isExterior 
                      ?   p/ro 
                      :   p/fo
                  )
                );
}
attribute<rdc_mm> result (posList, poly) := impl/geometry_mm[rdc_mm];
}

template ProcessPolygon
{
<I>// begin case parameters </I>
unit<uint32>        Exterior;
attribute<rdc_mm>   ExtGeometry(Exterior, poly);
unit<uint32>        Interior;
attribute<rdc_mm>   IntGeometry(Interior, poly);
attribute<Exterior> Parent_rel(Interior);
<I>// end case parameters</I>
container impl
{
   container IntUnion := optimized_union(
      Interior, Exterior, IntGeometry, Parent_rel
      );
   attribute<uint32> count(Exterior) := pcount(parent_rel);

   unit<uint32> ExtCopy := range(Exterior, 0, #Exterior)
   {
      attribute<uint32> count2 := union_data(., count);
   }
   unit<uint32> nonTrivialExterior := subset(ExtCopy/count2 > 0)
   {
      attribute<Exterior> Exterior_rel := 
         value(nr_OrgEntity, Exterior);
      attribute<rdc_mm>   diff(poly)   := 
        ExtGeometry[Exterior_rel]- IntUnion/result[Exterior_rel];
      attribute<rdc_mm> result(poly,Exterior) := 
         impl/nonTrivialExterior/diff[
            invert(impl/nonTrivialExterior/Exterior_rel)
         ];
   }
attribute<rdc_mm> result(poly,Exterior) := impl/count == 0 
   ? ExtGeometry 
   : impl/result;
attribute<int32>  area  (Exterior)      := area(result, Int32);
}

template union 
{
<I>// begin case parameters </I>
unit<uint32> child;
unit<uint32> parent;
attribute<rdc_mm> geometry(child, poly);
attribute<parent> parent_rel(child);
<I>// end case parameters </I>

attribute<rdc_mm> result(poly,parent) := 
   partitioned_union_polygon(geometry, parent_rel);
}

template optimized_union
{
<I>// begin case parameters </I>
unit<uint32> child;
unit<uint32> parent;
attribute<rdc_mm> geometry(child, poly);
attribute<parent> parent_rel(child);
<I>// end case parameters </I>

container impl 
{
   attribute<uint32> count(parent) := pcount(parent_rel);
   unit<uint32> childCopy := range(child, 0, #child);

   unit<uint32> nonTrivialChild := 
      subset((count != 1)[union_data(childCopy, parent_rel)])
   {
      attribute<child> child_rel := value(nr_OrgEntity, child);
      attribute<rdc_mm> union(poly,parent) := 
         partitioned_union_polygon(
              geometry[child_rel]
            , parent_rel[child_rel]
         );
   }
}
attribute<rdc_mm> result (poly,parent) := impl/count <= 1 
   ? geometry[invert(parent_rel)] 
   : impl/nonTrivialChild/union;
attribute<Int32>  area   (parent)      := area(result, Int32);
}

template one2one_union 
{
<I>// begin case parameters </I>
unit<uint32> child;
unit<uint32> parent;
attribute<rdc_mm> geometry(child, poly);
attribute<parent> parent_rel(child);
<I>// end case parameters </I>

container impl 
{
   parameter<bool> Check := 
      (#child == #parent) && all(parent_rel == ID(child));
}
attribute<rdc_mm> result(poly,parent) := union_data(parent, geometry)
, IntegrityCheck = "impl/Check";
}
</pre>