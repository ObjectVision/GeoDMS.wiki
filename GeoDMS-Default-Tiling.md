# Default tiling
By default, GeoDMS tiles data into segments of 256x256 blocks or 65536 rows.

# Tile pipelining
Most GeoDMS operators, even when reading data using, for instance, gdal.grid, can make use of tile pipelines, which means that data can be processed on a per tile basis by multiple threads. This can, in theory, reduce memory consumption significantly as there is no need to keep the full domain or compacted domain in memory. One property that can be set, for instance, when reading data pipelined is: LazyCalculated = "True".

# Optimal tiling of raster/grid SourceData
To optimally make use of GeoDMS's internal default tiling data model, it is best to provide SourceData in 256x256 tiled blocks or in blocks of 65536 rows. The former 2D block size is more common for raster/grid datasets; for instance, the [GeoTiff](https://gdal.org/drivers/raster/gtiff.html) format supports tiling. The tiling can be specified in most major GIS packages, for instance, QGIS, which uses GDAL under the hood. It can also be specified using [common gdal tools](https://gdal.org/en/stable/programs/gdalwarp.html), for instance **gdal_translate**:

```
gdal_translate -co TILED=YES -co BLOCKXSIZE=256 -co BLOCKYSIZE=256 -co COMPRESS=DEFLATE -co PREDICTOR=3 in.tif out.tif
```

> PREDICTOR=1 (default) = no predictor
> PREDICTOR=2 = horizontal difference, used for integer data
> PREDICTOR=3 = floating point predictor, specific for float data


Alternatively, slightly faster but larger file size with LZW compression:

```
gdal_translate -co TILED=YES -co BLOCKXSIZE=256 -co BLOCKYSIZE=256 -co COMPRESS=LZW in.tif out.tif
```

It can also be done for a whole set of file using PowerShell:

1. Check je PowerShell-versie: `pwsh --version` in een cmd. Krijg je een error? Dan heb je geen PowerShell 7. Installeer via `winget install Microsoft.PowerShell`. 
2. Maak een bestandje `retile.ps1` met onderstaand script daarin (met de juiste paden natuurlijk).
3. Open PowerShell 7 via start
4. Zet je OSgeo GDAL pad goed met `$env:PATH = "C:\Program Files\QGIS 3.40.7\bin;" + $env:PATH` (verander natuurlijk even het pad naar jouw qgis installatie).
5. En dan daarna verwijs je naar je gemaakte `retile.ps1` bestand, via bv `cd..`, oid tot je bij de juiste locatie bent. 

```
$inputDir = "H:\AHN2\DTM"
$outputDir = "H:\AHN2\DTM_tiled"
New-Item -ItemType Directory -Force -Path $outputDir | Out-Null

Get-ChildItem -Path $inputDir -Filter *.tif | ForEach-Object -Parallel {
    $output = Join-Path $using:outputDir $_.Name
    & gdal_translate -co TILED=YES -co BLOCKXSIZE=256 -co BLOCKYSIZE=256 -co COMPRESS=DEFLATE -co PREDICTOR=3 $_.FullName $output
} -ThrottleLimit 12
```

# Using suboptimal tiling
Huge performance waste can be observed when using the GeoDMS default tiling and a dataset with a tiling that diverts significantly from the default. For instance, reading a GeoTiff for the whole world, with a striped tiling of 1xN, with 1 row and N columns. This leads currently to the situation that in order to fill each internal tile of 256x256 pixels, 256 stripes need to be read. Which leads to reading (and possibly decompressing) the whole dataset multiple times. 