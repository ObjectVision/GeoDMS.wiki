---
title: Aggregaion example
permalink: /Aggregaion_example/
---

*\[Configuration examples\]: aggregation*

Introduction In multiple modelling applications data need to be
aggregated. This example presents how data can be aggregated from the
CBS neighborhood level towards districts and municipalities.

Domain units and relations In order to aggregate data from one domain
unit towards another domain unit, first configure:

the resulting domain units (see the units wijk/gemeente in the example).
relational attributes from the source domain unit towards the resulting
domain units (see the attributes buurt/wijk_rel and buurt/gemeente_rel
in the example). In/Output In the example the input is a CBS
neighborhood (buurt) table, which can be downloaded from the CBS
website.

The output are three attributes at the district (wijk) and municipality
(gemeente) level:

SUM_AANT_INW: the sum of the number of inhabitants MEAN_P_00_14_JR: the
average of the percentage of inhabitants between 0 and 14 years on the
total number of inhabitants MEAN_WE_P_00_14_JR: the weighted average of
the percentage of inhabitants between 0 and 14 years on the total number
of inhabitants, using the number of inhabitants as weight. Example
container aggregation {

`  container units`
`  {`
`     unit`<uint32>`  nr_inh := BaseUnit('inhabitant', uint32);`
`     unit`<float32>` ratio  := float32(nr_inh) / float32(nr_inh);`
`     unit`<float32>` perc   := 100f * ratio;`
`  }`
`  unit`<uint32>` buurt`
`  :  StorageName     = "%SourceDataDir%/CBS/2017/buurt_2017.shp"`
`  ,  StorageType     = "gdal.vect"`
`  ,  StorageReadOnly = "True"`
`  ,  SyncMode        = "none"`
`  {`
`     attribute`<string>` BU_code;`
`     attribute`<int32>`  AANT_INW;`
`     attribute`<int32>`  P_00_14_JR;`

`     // DEF variants used to set correct missing values in the GeoDMS`
`     attribute`<units/nr_inh>` AANT_INW_DEF   := `
`        AANT_INW   >= 0i ? AANT_INW[units/nr_inh] : 0[units/nr_inh] / 0;`
`     attribute`<units/perc>`   P_00_14_JR_DEF := `
`        P_00_14_JR >= 0i && P_00_14_JR <= 100i `
`           ? P_00_14_JR[units/perc] `
`           : 0[units/perc] / 0f;`

`     attribute`<string>`   wijk_part     := substr(buurt/BU_code,0,7);`
`     attribute`<string>`   gemeente_part := substr(buurt/BU_code,0,5);`

`     attribute`<wijk>`     wijk_rel      := rlookup(wijk_part, wijk/values);`
`     attribute`<gemeente>` gemeente_rel  := rlookup(gemeente_part, gemeente/values);`
`  }`
`  unit`<uint32>` wijk := unique(buurt/wijk_part)`
`  {`
`     attribute`<string>`       WK_code            := 'WK' + values;`
`     attribute`<units/nr_inh>` SUM_AANT_INW       :=  `
`        sum(buurt/AANT_INW_DEF, buurt/wijk_rel);`
`     attribute`<units/perc>`   MEAN_P_00_14_JR    := `
`        mean(buurt/P_00_14_JR_DEF, buurt/wijk_rel);`
`     attribute`<units/perc>`   MEAN_WE_P_00_14_JR := `
`        sum(buurt/P_00_14_JR_DEF * float32(buurt/AANT_INW_DEF)`
`           , buurt/wijk_rel) `
`      / sum(float32(buurt/AANT_INW_DEF), buurt/wijk_rel);`
`  }`
`  unit`<uint32>` gemeente := unique(buurt/gemeente_part)`
`  {`
`     attribute`<string>`       GM_code            := 'GM' + values;`
`     attribute`<units/nr_inh>` SUM_AANT_INW       :=  `
`        sum(buurt/AANT_INW_DEF, buurt/gemeente_rel);`
`     attribute`<units/perc>`   MEAN_P_00_14_JR    := `
`        mean(buurt/P_00_14_JR_DEF, buurt/gemeente_rel);`
`     attribute`<units/perc>`   MEAN_WE_P_00_14_JR := `
`        sum(buurt/P_00_14_JR_DEF * float32(buurt/AANT_INW_DEF)`
`           , buurt/gemeente_rel) `
`      / sum(float32(buurt/AANT_INW_DEF), buurt/gemeente_rel);`
`  }`

}