---
title: Polygon features from XML_GML files
permalink: /Polygon_features_from_XML_GML_files/
---

## GML polygon

This example shows how polygon data can be read and processed from a
[GML](https://en.wikipedia.org/wiki/Geography_Markup_Language) data
source. The example reads and processes pand geometries from the
[BAG](/Basis_Registratie_Adressen_en_Gebouwen,_BAG "wikilink").

We advice to put the templates in a separate configuration file.

[`container`](/container "wikilink")` pand`
`{`
`   `[`attribute`](/attribute "wikilink")<string>` FileName(File):`
`      ['9999PND08012016-000001.xml','9999PND008012016-000003.xml'];`
`   `[`attribute`](/attribute "wikilink")<String>` XmlData (File)`
`   :   `[`StorageType`](/StorageType "wikilink")` = "strfiles"`
`   ,   `[`StorageName`](/StorageName "wikilink")` = "%SourceDataDir%/BAG";`

`  `[`container`](/container "wikilink")` ParsedXML  := parse_xml(XmlData, scheme);`
`  `[`container`](/container "wikilink")` geoBuilder := ProcessGmlPolygon(ParsedXML/bag_LVC_pand,false);`
`  `
`  `[`template`](/template "wikilink")` scheme`
`  {`
`     `[`unit`](/unit "wikilink")<uint32>` bag_LVC_pand `
`     {`
`        `[`attribute`](/attribute "wikilink")<string>` bag_LVC_identificatie;`

`        `[`unit`](/unit "wikilink")<uint32>` gml_Polygon `
`        {`
`           `[`unit`](/unit "wikilink")<uint32>` gml_posList`
`           {`
`              `[`attribute`](/attribute "wikilink")<string>` srsDimension;`
`              `[`attribute`](/attribute "wikilink")<string>` count;`
`           }`
`        }`
`        `[`unit`](/unit "wikilink")<uint32>` gml_Interior `
`        {`
`           `[`unit`](/unit "wikilink")<uint32>` gml_posList`
`           {`
`              `[`attribute`](/attribute "wikilink")<string>` srsDimension;`
`              `[`attribute`](/attribute "wikilink")<string>` count;`
`           }`
`        }`
`    }`
`}`
`// `[`templates`](/template "wikilink")` for processing polygon geometries`
[`template`](/template "wikilink")` ProcessGmlPolygon`
`{`
`   // begin case `[`parameters`](/parameter "wikilink")
`   `[`unit`](/unit "wikilink")<uint32>`    gmlContext;`
`   `[`parameter`](/parameter "wikilink")<bool>` hasMultiplePolygons;`
`   // end case `[`parameters`](/parameter "wikilink")

`   `[`container`](/container "wikilink")` impl := ProcessGmlPolygonImpl(gmlContext/gml_Polygon);`
`   `[`parameter`](/parameter "wikilink")<string>` geometry_expr:= hasMultiplePolygons`
`      ?   '`[`templates`](/template "wikilink")`/optimized_union(`
`              impl/gmlPolygon`
`            , gmlContext`
`            , impl/Polygon/result`
`            , impl/gmlPolygon/Parent_rel`
`          )'`
`      :   '`[`templates`](/template "wikilink")`/one2one_union(`
`             impl/gmlPolygon`
`           , gmlContext`
`           , impl/Polygon/result`
`           , impl/gmlPolygon/Parent_rel`
`          )';`
`   `[`container`](/container "wikilink")` geometry := = geometry_expr;`
`   `[`attribute`](/attribute "wikilink")<rdc_mm>` result (gmlContext, polygon) := geometry/result;`
`}`

[`template`](/template "wikilink")` ProcessGmlPolygonImpl`
`{`
`   // begin case `[`parameters`](/parameter "wikilink")
`   `[`unit`](/unit "wikilink")<uint32>` gmlPolygon;`
`   // end case `[`parameters`](/parameter "wikilink")

`   `[`container`](/container "wikilink")` Exterior := ProcessLinearRing(gmlPolygon, true);`
`   `[`container`](/container "wikilink")` Interior := ProcessLinearRing(gmlPolygon/gml_Interior, false);`
`   `[`container`](/container "wikilink")` Polygon  := ProcessPolygon(`
`      gmlPolygon,              Exterior/geometry_mm, `
`      gmlPolygon/gml_Interior, Interior/geometry_mm,`
`      gmlPolygon/gml_Interior/Parent_rel`
`      );`
`}`

[`template`](/template "wikilink")` ProcessLinearRing`
`{`
`   // begin case `[`parameters`](/parameter "wikilink")
`   `[`unit`](/unit "wikilink")<uint32>` parsedXMLsrc;`
`   `[`parameter`](/parameter "wikilink")<bool>` isExt; // exterior`
`   // end case `[`parameters`](/parameter "wikilink")

`   `[`container`](/container "wikilink")` impl `
`   {`
`      `[`container`](/container "wikilink")` posList := ProcessPosList(parsedXMLsrc/gml_posList, isExt);`
`      `[`container`](/container "wikilink")` union   := one2one_union(`
`          parsedXMLsrc/gml_posList`
`        , parsedXMLsrc`
`        , posList/result`
`        , parsedXMLsrc/gml_posList/Parent_rel`
`        );`
`    }`
`    `[`attribute`](/attribute "wikilink")<rdc_mm>` geometry_mm(poly,parsedXMLsrc) := impl/union/result;`
`}`

[`template`](/template "wikilink")` ProcessPosList`
`{`
`   // begin case `[`parameters`](/parameter "wikilink")
`   `[`unit`](/unit "wikilink")<uint32>` posList;`
`   `[`parameter`](/parameter "wikilink")<bool>` isExterior;`
`   // end case `[`parameters`](/parameter "wikilink")

`   `[`unit`](/unit "wikilink")<uint32>` impl := posList`
`   {`
`      `[`attribute`](/attribute "wikilink")<string>`  values := `
`         _ValuesTable/Values[value_rel];`
`      `[`attribute`](/attribute "wikilink")<string>`  str_sequence := `
`         '{'+string(uint32(count) * uint32(srsDimension)) +':'+ values +'}'`
`      ,  IntegrityCheck = "srsDimension == '2' || srsDimension == '3'";`
`      `[`attribute`](/attribute "wikilink")<Float64>` f64_sequence(poly) := Float64Seq(str_sequence);`

`      `[`unit`](/unit "wikilink")<uint32>` posList`[`unit`](/unit "wikilink")` := range(uint32, 0, #posList)`
`      {`
`         `[`attribute`](/attribute "wikilink")<uint32>` nrCoordPerPoint := `
`            union_data(posList`[`unit`](/unit "wikilink")`, uint32(srsDimension));`
`      }`
`      `[`unit`](/unit "wikilink")<uint32>` coordinates := `
`         sequence2points(union_data(posList`[`unit`](/unit "wikilink")`, f64_sequence));`

`      `[`unit`](/unit "wikilink")<uint32>` p := `
`         subset(`
`                  coordinates/ordinal `
`                % posList`[`unit`](/unit "wikilink")`/nrCoordPerPoint[coordinates/SequenceNr] == 0`
`               )`
`      {`
`         `[`attribute`](/attribute "wikilink")<float64>`      x    := coordinates/point[nr_OrgEntity  ];`
`         `[`attribute`](/attribute "wikilink")<float64>`      y    := coordinates/point[nr_OrgEntity+1];`
`         `[`attribute`](/attribute "wikilink")<rdc_mm>`       p_mm := `
`            point(Round(y * 1000.0), Round(x * 1000.0), rdc_mm);`
`         `[`attribute`](/attribute "wikilink")`<posList`[`unit`](/unit "wikilink")`>  s    := `
`            coordinates/SequenceNr[nr_OrgEntity];`
`         `[`attribute`](/attribute "wikilink")<uint32>`       fo   := `
`              coordinates/ordinal[nr_OrgEntity]`
`            / posList`[`unit`](/unit "wikilink")`/nrCoordPerPoint[s];`
`         `[`attribute`](/attribute "wikilink")<uint32>`       ro   := `
`            pcount(s)[s]- fo - 1;`
`      }`
`      `[`attribute`](/attribute "wikilink")<rdc_mm>` geometry_mm (poly) := `
`         union_data(`
`                     posList`
`                   , points2sequence_pso(`
`                         p/p_mm, p/s`
`                       , isExterior `
`                         ?   p/ro `
`                         :   p/fo`
`                     )`
`                   );`
`   }`
`   `[`attribute`](/attribute "wikilink")<rdc_mm>` result (posList, poly) := impl/geometry_mm[rdc_mm];`
`}`

[`template`](/template "wikilink")` ProcessPolygon`
`{`
`   // begin case `[`parameters`](/parameter "wikilink")
`   `[`unit`](/unit "wikilink")<uint32>`        Exterior;`
`   `[`attribute`](/attribute "wikilink")<rdc_mm>`   ExtGeometry(Exterior, poly);`
`   `[`unit`](/unit "wikilink")<uint32>`        Interior;`
`   `[`attribute`](/attribute "wikilink")<rdc_mm>`   IntGeometry(Interior, poly);`
`   `[`attribute`](/attribute "wikilink")<Exterior>` Parent_rel(Interior);`
`   // end case `[`parameters`](/parameter "wikilink")`   `[`container`](/container "wikilink")` impl`
`   {`
`      `[`container`](/container "wikilink")` IntUnion := optimized_union(`
`         Interior, Exterior, IntGeometry, Parent_rel`
`         );`
`      `[`attribute`](/attribute "wikilink")<uint32>` count(Exterior) := pcount(parent_rel);`

`      `[`unit`](/unit "wikilink")<uint32>` ExtCopy := range(Exterior, 0, #Exterior)`
`      {`
`         `[`attribute`](/attribute "wikilink")<uint32>` count2 := union_data(., count);`
`      }`
`      `[`unit`](/unit "wikilink")<uint32>` nonTrivialExterior := subset(ExtCopy/count2 > 0)`
`      {`
`         `[`attribute`](/attribute "wikilink")<Exterior>` Exterior_rel := `
`            value(nr_OrgEntity, Exterior);`
`         `[`attribute`](/attribute "wikilink")<rdc_mm>`   diff(poly)   := `
`           ExtGeometry[Exterior_rel]- IntUnion/result[Exterior_rel];`
`         `[`attribute`](/attribute "wikilink")<rdc_mm>` result(poly,Exterior) := `
`            impl/nonTrivialExterior/diff[`
`               invert(impl/nonTrivialExterior/Exterior_rel)`
`            ];`
`      }`
`   `[`attribute`](/attribute "wikilink")<rdc_mm>` result(poly,Exterior) := impl/count == 0 `
`      ? ExtGeometry `
`      : impl/result;`
`   `[`attribute`](/attribute "wikilink")<int32>`  area  (Exterior)      := area(result, Int32);`
`}`

[`template`](/template "wikilink")` union `
`{`
`   // begin case `[`parameters`](/parameter "wikilink")
`   `[`unit`](/unit "wikilink")<uint32>` child;`
`   `[`unit`](/unit "wikilink")<uint32>` parent;`
`   `[`attribute`](/attribute "wikilink")<rdc_mm>` geometry(child, poly);`
`   `[`attribute`](/attribute "wikilink")<parent>` parent_rel(child);`
`   // end case `[`parameters`](/parameter "wikilink")

`   `[`attribute`](/attribute "wikilink")<rdc_mm>` result(poly,parent) := `
`      partitioned_union_polygon(geometry, parent_rel);`
`}`

[`template`](/template "wikilink")` optimized_union`
`{`
`   // begin case `[`parameters`](/parameter "wikilink")
`   `[`unit`](/unit "wikilink")<uint32>` child;`
`   `[`unit`](/unit "wikilink")<uint32>` parent;`
`   `[`attribute`](/attribute "wikilink")<rdc_mm>` geometry(child, poly);`
`   `[`attribute`](/attribute "wikilink")<parent>` parent_rel(child);`
`   // end case `[`parameters`](/parameter "wikilink")

`   `[`container`](/container "wikilink")` impl `
`   {`
`      `[`attribute`](/attribute "wikilink")<uint32>` count(parent) := pcount(parent_rel);`
`      `[`unit`](/unit "wikilink")<uint32>` childCopy := range(child, 0, #child);`

`      `[`unit`](/unit "wikilink")<uint32>` nonTrivialChild := `
`         subset((count != 1)[union_data(childCopy, parent_rel)])`
`      {`
`         `[`attribute`](/attribute "wikilink")<child>` child_rel := value(nr_OrgEntity, child);`
`         `[`attribute`](/attribute "wikilink")<rdc_mm>` union(poly,parent) := `
`            partitioned_union_polygon(`
`                 geometry[child_rel]`
`               , parent_rel[child_rel]`
`            );`
`      }`
`   }`
`   `[`attribute`](/attribute "wikilink")<rdc_mm>` result (poly,parent) := impl/count <= 1 `
`      ? geometry[invert(parent_rel)] `
`      : impl/nonTrivialChild/union;`
`   `[`attribute`](/attribute "wikilink")<Int32>`  area   (parent)      := area(result, Int32);`
`}`

[`template`](/template "wikilink")` one2one_union `
`{`
`   // begin case `[`parameters`](/parameter "wikilink")
`   `[`unit`](/unit "wikilink")<uint32>` child;`
`   `[`unit`](/unit "wikilink")<uint32>` parent;`
`   `[`attribute`](/attribute "wikilink")<rdc_mm>` geometry(child, poly);`
`   `[`attribute`](/attribute "wikilink")<parent>` parent_rel(child);`
`   // end case `[`parameters`](/parameter "wikilink")`        `
`   `
`   `[`container`](/container "wikilink")` impl `
`   {`
`      `[`parameter`](/parameter "wikilink")<bool>` Check := `
`         (#child == #parent) && all(parent_rel == ID(child));`
`   }`
`   `[`attribute`](/attribute "wikilink")<rdc_mm>` result(poly,parent) := union_data(parent, geometry)`
`   , IntegrityCheck = "impl/Check";`
`}`