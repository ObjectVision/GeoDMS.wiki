# Full test process

## what is tested
For each release a full test is performed, checking:
- if the results of projects are still the same/comparable
- the performance of projects
- the highest committed RAM memory charged

A setup can already be made available on the [[releases]] page before the test results are ready, but then as pre-lease.   
After the tests results are checked and published, the version may become the (latest) release. 

## current tests

Test|administrator|source
T010 Operator test (multiple MT variants)|Martin|https://github.com/ObjectVision/GeoDMS-Test
T050 Storage Write Shape Polygon Folder Compare|Martin|https://github.com/ObjectVision/GeoDMS-Test
T060 Storage BAGSnapshot Utrecht GeoPackage Compare|Martin|https://github.com/ObjectVision/GeoDMS-Test

T100 network connect|Martin|https://github.com/ObjectVision/GeoDMS-Test
T102 network od pc6 sparse|Martin|https://github.com/ObjectVision/GeoDMS-Test
T151 conversie bl rd test|Martin|https://github.com/ObjectVision/GeoDMS-Test

T1630 expandtests (multiple MT variants)|Martin|https://github.com/ObjectVision/GeoDMS-Test
T1640 value info
t1642 value info group by
<html>

<body>
<!--StartFragment-->
GeoDMS performancetest resultsversions:14.8.0...13.0.2 | version: 14.8.0build: Releaseplatform: x64multi tasking: S1S2S3operating system: Windows 10computername: OVSRV05 | version: 14.7.1build: Releaseplatform: x64multi tasking: S1S2S3operating system: Windows 10computername: OVSRV05 | version: 14.7.0build: Releaseplatform: x64multi tasking: S1S2S3operating system: Windows 10computername: OVSRV05 | version: 14.6.0build: Releaseplatform: x64multi tasking: S1S2S3operating system: Windows 10computername: OVSRV05 | version: 14.5.0build: Releaseplatform: x64multi tasking: S1S2S3operating system: Windows 10computername: OVSRV05 | version: 14.4.2build: Releaseplatform: x64multi tasking: S1S2S3operating system: Windows 10computername: OVSRV05 | version: 14.4.0build: Releaseplatform: x64multi tasking: S1S2S3operating system: Windows 10computername: OVSRV05 | version: 14.3.2build: Releaseplatform: x64multi tasking: S1S2S3operating system: Windows 10computername: OVSRV05 | version: 13.3.1build: Releaseplatform: x64multi tasking: S1S2S3operating system: Windows 10computername: OVSRV05 | version: 13.0.2build: Releaseplatform: x64multi tasking: S1S2S3operating system: Windows 10computername: OVSRV05
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
t010 operator test C1C2C3 | description: operator testsize indication: number unique tests: 1292result: OKtest started at: 2024 01 04 : 17.17.32duration: 0d 0h 0m 3sHighest CommitCharge: 24[MB] | description: operator testsize indication: number unique tests: 1292result: OKtest started at: 2023 12 18 : 17.18.43duration: 0d 0h 0m 3sHighest CommitCharge: 23[MB] | description: operator testsize indication: number unique tests: 1292result: OKtest started at: 2023 12 05 : 16.41.26duration: 0d 0h 0m 3sHighest CommitCharge: 23[MB] | description: operator testsize indication: number unique tests: 1275result: OKtest started at: 2023 11 08 : 17.27.23duration: 0d 0h 0m 3sHighest CommitCharge: 23[MB] | description: operator testsize indication: number unique tests: 1275result: OKtest started at: 2023 11 03 : 17.33.34duration: 0d 0h 0m 3sHighest CommitCharge: 23[MB] | description: operator testsize indication: number unique tests: 1275result: OKtest started at: 2023 10 20 : 15.19.51duration: 0d 0h 0m 3sHighest CommitCharge: 24[MB] | description: operator testsize indication: number unique tests: 1275result: OKtest started at: 2023 10 17 : 15.52.04duration: 0d 0h 0m 4sHighest CommitCharge: 24[MB] | description: operator testsize indication: number unique tests: 1275result: OKtest started at: 2023 10 13 : 13.49.29duration: 0d 0h 0m 4sHighest CommitCharge: Not (Yet) Measured | description: operator testsize indication: number unique tests: 1243result: Falsetest started at: 2023 09 13 : 10.05.37duration: 0d 0h 0m 3sHighest CommitCharge: Not (Yet) Measured | description: operator testsize indication: number unique tests: 1243result: OKtest started at: 2023 08 25 : 11.41.35duration: 0d 0h 0m 3sHighest CommitCharge: Not (Yet) Measured
t010 operator test C1C2S3 | description: operator testsize indication: number unique tests: 1292result: OKtest started at: 2024 01 04 : 17.17.42duration: 0d 0h 0m 3sHighest CommitCharge: 24[MB] | description: operator testsize indication: number unique tests: 1292result: OKtest started at: 2023 12 18 : 17.18.56duration: 0d 0h 0m 3sHighest CommitCharge: 23[MB] | description: operator testsize indication: number unique tests: 1292result: OKtest started at: 2023 12 05 : 16.41.36duration: 0d 0h 0m 4sHighest CommitCharge: 23[MB] | description: operator testsize indication: number unique tests: 1275result: OKtest started at: 2023 11 08 : 17.27.33duration: 0d 0h 0m 4sHighest CommitCharge: 23[MB] | description: operator testsize indication: number unique tests: 1275result: OKtest started at: 2023 11 03 : 17.33.44duration: 0d 0h 0m 4sHighest CommitCharge: 23[MB] | description: operator testsize indication: number unique tests: 1275result: OKtest started at: 2023 10 20 : 15.20.01duration: 0d 0h 0m 3sHighest CommitCharge: 24[MB] | description: operator testsize indication: number unique tests: 1275result: OKtest started at: 2023 10 17 : 15.52.16duration: 0d 0h 0m 4sHighest CommitCharge: 24[MB] | description: operator testsize indication: number unique tests: 1275result: OKtest started at: 2023 10 13 : 13.49.41duration: 0d 0h 0m 4sHighest CommitCharge: Not (Yet) Measured | description: operator testsize indication: number unique tests: 1243result: Falsetest started at: 2023 09 13 : 10.05.47duration: 0d 0h 0m 4sHighest CommitCharge: Not (Yet) Measured | description: operator testsize indication: number unique tests: 1243result: OKtest started at: 2023 08 25 : 11.41.45duration: 0d 0h 0m 3sHighest CommitCharge: Not (Yet) Measured
t010 operator test C1S2C3 | description: operator testsize indication: number unique tests: 1292result: OKtest started at: 2024 01 04 : 17.17.39duration: 0d 0h 0m 3sHighest CommitCharge: 24[MB] | description: operator testsize indication: number unique tests: 1292result: OKtest started at: 2023 12 18 : 17.18.52duration: 0d 0h 0m 4sHighest CommitCharge: 23[MB] | description: operator testsize indication: number unique tests: 1292result: OKtest started at: 2023 12 05 : 16.41.33duration: 0d 0h 0m 3sHighest CommitCharge: 23[MB] | description: operator testsize indication: number unique tests: 1275result: OKtest started at: 2023 11 08 : 17.27.30duration: 0d 0h 0m 3sHighest CommitCharge: 23[MB] | description: operator testsize indication: number unique tests: 1275result: OKtest started at: 2023 11 03 : 17.33.41duration: 0d 0h 0m 3sHighest CommitCharge: 23[MB] | description: operator testsize indication: number unique tests: 1275result: OKtest started at: 2023 10 20 : 15.19.59duration: 0d 0h 0m 2sHighest CommitCharge: 24[MB] | description: operator testsize indication: number unique tests: 1275result: OKtest started at: 2023 10 17 : 15.52.13duration: 0d 0h 0m 3sHighest CommitCharge: 24[MB] | description: operator testsize indication: number unique tests: 1275result: OKtest started at: 2023 10 13 : 13.49.38duration: 0d 0h 0m 3sHighest CommitCharge: Not (Yet) Measured | description: operator testsize indication: number unique tests: 1243result: Falsetest started at: 2023 09 13 : 10.05.44duration: 0d 0h 0m 3sHighest CommitCharge: Not (Yet) Measured | description: operator testsize indication: number unique tests: 1243result: OKtest started at: 2023 08 25 : 11.41.42duration: 0d 0h 0m 3sHighest CommitCharge: Not (Yet) Measured
t010 operator test C1S2S3 | description: operator testsize indication: number unique tests: 1292result: OKtest started at: 2024 01 04 : 17.17.51duration: 0d 0h 0m 3sHighest CommitCharge: 24[MB] | description: operator testsize indication: number unique tests: 1292result: OKtest started at: 2023 12 18 : 17.19.03duration: 0d 0h 0m 3sHighest CommitCharge: 23[MB] | description: operator testsize indication: number unique tests: 1292result: OKtest started at: 2023 12 05 : 16.41.44duration: 0d 0h 0m 3sHighest CommitCharge: 23[MB] | description: operator testsize indication: number unique tests: 1275result: OKtest started at: 2023 11 08 : 17.27.41duration: 0d 0h 0m 3sHighest CommitCharge: 23[MB] | description: operator testsize indication: number unique tests: 1275result: OKtest started at: 2023 11 03 : 17.33.53duration: 0d 0h 0m 3sHighest CommitCharge: 23[MB] | description: operator testsize indication: number unique tests: 1275result: OKtest started at: 2023 10 20 : 15.20.08duration: 0d 0h 0m 3sHighest CommitCharge: 24[MB] | description: operator testsize indication: number unique tests: 1275result: OKtest started at: 2023 10 17 : 15.52.25duration: 0d 0h 0m 3sHighest CommitCharge: 24[MB] | description: operator testsize indication: number unique tests: 1275result: OKtest started at: 2023 10 13 : 13.49.51duration: 0d 0h 0m 3sHighest CommitCharge: Not (Yet) Measured | description: operator testsize indication: number unique tests: 1243result: Falsetest started at: 2023 09 13 : 10.05.55duration: 0d 0h 0m 3sHighest CommitCharge: Not (Yet) Measured | description: operator testsize indication: number unique tests: 1243result: OKtest started at: 2023 08 25 : 11.41.53duration: 0d 0h 0m 3sHighest CommitCharge: Not (Yet) Measured
t010 operator test S1C2C3 | description: operator testsize indication: number unique tests: 1292result: OKtest started at: 2024 01 04 : 17.17.35duration: 0d 0h 0m 2sHighest CommitCharge: 24[MB] | description: operator testsize indication: number unique tests: 1292result: OKtest started at: 2023 12 18 : 17.18.47duration: 0d 0h 0m 2sHighest CommitCharge: 23[MB] | description: operator testsize indication: number unique tests: 1292result: OKtest started at: 2023 12 05 : 16.41.29duration: 0d 0h 0m 2sHighest CommitCharge: 23[MB] | description: operator testsize indication: number unique tests: 1275result: OKtest started at: 2023 11 08 : 17.27.26duration: 0d 0h 0m 2sHighest CommitCharge: 23[MB] | description: operator testsize indication: number unique tests: 1275result: OKtest started at: 2023 11 03 : 17.33.37duration: 0d 0h 0m 2sHighest CommitCharge: 23[MB] | description: operator testsize indication: number unique tests: 1275result: OKtest started at: 2023 10 20 : 15.19.54duration: 0d 0h 0m 2sHighest CommitCharge: 24[MB] | description: operator testsize indication: number unique tests: 1275result: OKtest started at: 2023 10 17 : 15.52.08duration: 0d 0h 0m 2sHighest CommitCharge: 24[MB] | description: operator testsize indication: number unique tests: 1275result: OKtest started at: 2023 10 13 : 13.49.33duration: 0d 0h 0m 2sHighest CommitCharge: Not (Yet) Measured | description: operator testsize indication: number unique tests: 1243result: Falsetest started at: 2023 09 13 : 10.05.40duration: 0d 0h 0m 2sHighest CommitCharge: Not (Yet) Measured | description: operator testsize indication: number unique tests: 1243result: OKtest started at: 2023 08 25 : 11.41.38duration: 0d 0h 0m 2sHighest CommitCharge: Not (Yet) Measured
t010 operator test S1C2S3 | description: operator testsize indication: number unique tests: 1292result: OKtest started at: 2024 01 04 : 17.17.46duration: 0d 0h 0m 2sHighest CommitCharge: 24[MB] | description: operator testsize indication: number unique tests: 1292result: OKtest started at: 2023 12 18 : 17.18.59duration: 0d 0h 0m 1sHighest CommitCharge: 23[MB] | description: operator testsize indication: number unique tests: 1292result: OKtest started at: 2023 12 05 : 16.41.40duration: 0d 0h 0m 2sHighest CommitCharge: 23[MB] | description: operator testsize indication: number unique tests: 1275result: OKtest started at: 2023 11 08 : 17.27.37duration: 0d 0h 0m 2sHighest CommitCharge: 23[MB] | description: operator testsize indication: number unique tests: 1275result: OKtest started at: 2023 11 03 : 17.33.48duration: 0d 0h 0m 3sHighest CommitCharge: 23[MB] | description: operator testsize indication: number unique tests: 1275result: OKtest started at: 2023 10 20 : 15.20.04duration: 0d 0h 0m 2sHighest CommitCharge: 24[MB] | description: operator testsize indication: number unique tests: 1275result: OKtest started at: 2023 10 17 : 15.52.20duration: 0d 0h 0m 2sHighest CommitCharge: 24[MB] | description: operator testsize indication: number unique tests: 1275result: OKtest started at: 2023 10 13 : 13.49.45duration: 0d 0h 0m 2sHighest CommitCharge: Not (Yet) Measured | description: operator testsize indication: number unique tests: 1243result: Falsetest started at: 2023 09 13 : 10.05.51duration: 0d 0h 0m 2sHighest CommitCharge: Not (Yet) Measured | description: operator testsize indication: number unique tests: 1243result: OKtest started at: 2023 08 25 : 11.41.48duration: 0d 0h 0m 3sHighest CommitCharge: Not (Yet) Measured
t010 operator test S1S2C3 | description: operator testsize indication: number unique tests: 1292result: OKtest started at: 2024 01 04 : 17.17.37duration: 0d 0h 0m 2sHighest CommitCharge: 24[MB] | description: operator testsize indication: number unique tests: 1292result: OKtest started at: 2023 12 18 : 17.18.49duration: 0d 0h 0m 3sHighest CommitCharge: 23[MB] | description: operator testsize indication: number unique tests: 1292result: OKtest started at: 2023 12 05 : 16.41.31duration: 0d 0h 0m 2sHighest CommitCharge: 23[MB] | description: operator testsize indication: number unique tests: 1275result: OKtest started at: 2023 11 08 : 17.27.28duration: 0d 0h 0m 2sHighest CommitCharge: 23[MB] | description: operator testsize indication: number unique tests: 1275result: OKtest started at: 2023 11 03 : 17.33.39duration: 0d 0h 0m 2sHighest CommitCharge: 23[MB] | description: operator testsize indication: number unique tests: 1275result: OKtest started at: 2023 10 20 : 15.19.56duration: 0d 0h 0m 2sHighest CommitCharge: 24[MB] | description: operator testsize indication: number unique tests: 1275result: OKtest started at: 2023 10 17 : 15.52.10duration: 0d 0h 0m 3sHighest CommitCharge: 24[MB] | description: operator testsize indication: number unique tests: 1275result: OKtest started at: 2023 10 13 : 13.49.35duration: 0d 0h 0m 3sHighest CommitCharge: Not (Yet) Measured | description: operator testsize indication: number unique tests: 1243result: Falsetest started at: 2023 09 13 : 10.05.42duration: 0d 0h 0m 2sHighest CommitCharge: Not (Yet) Measured | description: operator testsize indication: number unique tests: 1243result: OKtest started at: 2023 08 25 : 11.41.40duration: 0d 0h 0m 2sHighest CommitCharge: Not (Yet) Measured
t010 operator test S1S2S3 | description: operator testsize indication: number unique tests: 1292result: OKtest started at: 2024 01 04 : 17.17.48duration: 0d 0h 0m 3sHighest CommitCharge: 24[MB] | description: operator testsize indication: number unique tests: 1292result: OKtest started at: 2023 12 18 : 17.19.00duration: 0d 0h 0m 2sHighest CommitCharge: 23[MB] | description: operator testsize indication: number unique tests: 1292result: OKtest started at: 2023 12 05 : 16.41.42duration: 0d 0h 0m 2sHighest CommitCharge: 23[MB] | description: operator testsize indication: number unique tests: 1275result: OKtest started at: 2023 11 08 : 17.27.39duration: 0d 0h 0m 2sHighest CommitCharge: 23[MB] | description: operator testsize indication: number unique tests: 1275result: OKtest started at: 2023 11 03 : 17.33.51duration: 0d 0h 0m 2sHighest CommitCharge: 23[MB] | description: operator testsize indication: number unique tests: 1275result: OKtest started at: 2023 10 20 : 15.20.06duration: 0d 0h 0m 2sHighest CommitCharge: 24[MB] | description: operator testsize indication: number unique tests: 1275result: OKtest started at: 2023 10 17 : 15.52.22duration: 0d 0h 0m 3sHighest CommitCharge: 24[MB] | description: operator testsize indication: number unique tests: 1275result: OKtest started at: 2023 10 13 : 13.49.47duration: 0d 0h 0m 4sHighest CommitCharge: Not (Yet) Measured | description: operator testsize indication: number unique tests: 1243result: Falsetest started at: 2023 09 13 : 10.05.53duration: 0d 0h 0m 2sHighest CommitCharge: Not (Yet) Measured | description: operator testsize indication: number unique tests: 1243result: OKtest started at: 2023 08 25 : 11.41.51duration: 0d 0h 0m 2sHighest CommitCharge: Not (Yet) Measured
t050 Storage Write Shape Polygon Folder Compare | description: t050_Storage_Write_Shape_Polygon_Folder_Compare:result: Ok, all files are identicaltest started at: 2024 01 04 : 19.32.38duration: 0d 0h 0m 0sHighest CommitCharge: 24[MB] | description: t050_Storage_Write_Shape_Polygon_Folder_Compare:result: Ok, all files are identicaltest started at: 2023 12 18 : 19.35.34duration: 0d 0h 0m 0sHighest CommitCharge: 23[MB] | description: t050_Storage_Write_Shape_Polygon_Folder_Compare:result: Ok, all files are identicaltest started at: 2023 12 05 : 19.33.15duration: 0d 0h 0m 1sHighest CommitCharge: 23[MB] | description: t050_Storage_Write_Shape_Polygon_Folder_Compare:result: Ok, all files are identicaltest started at: 2023 11 08 : 19.42.55duration: 0d 0h 0m 0sHighest CommitCharge: 23[MB] | description: t050_Storage_Write_Shape_Polygon_Folder_Compare:result: Ok, all files are identicaltest started at: 2023 11 03 : 19.52.35duration: 0d 0h 0m 0sHighest CommitCharge: 23[MB] | description: t050_Storage_Write_Shape_Polygon_Folder_Compare:result: Ok, all files are identicaltest started at: 2023 10 20 : 17.30.48duration: 0d 0h 0m 1sHighest CommitCharge: 24[MB] | description: t050_Storage_Write_Shape_Polygon_Folder_Compare:result: Ok, all files are identicaltest started at: 2023 10 17 : 18.36.36duration: 0d 0h 0m 0sHighest CommitCharge: Not (Yet) Measured | description: t050_Storage_Write_Shape_Polygon_Folder_Compare:result: Ok, all files are identicaltest started at: 2023 10 13 : 15.04.16duration: 0d 0h 0m 0sHighest CommitCharge: Not (Yet) Measured | description: t050_Storage_Write_Shape_Polygon_Folder_Compare:result: Ok, all files are identicaltest started at: 2023 09 01 : 15.10.35duration: 0d 0h 0m 0sHighest CommitCharge: Not (Yet) Measured | description: t050_Storage_Write_Shape_Polygon_Folder_Compare:result: Ok, all files are identicaltest started at: 2023 08 25 : 13.29.23duration: 0d 0h 0m 0sHighest CommitCharge: Not (Yet) Measured
t060 Storage BAGSnapshot Utrecht GeoPackage Compare | description: t060_Storage_BAGSnapshot_Utrecht_GeoPackage_Compare:result: OK, file size equalstest started at: 2024 01 04 : 19.32.38duration: 0d 0h 2m 40sHighest CommitCharge: 4470[MB] | description: t060_Storage_BAGSnapshot_Utrecht_GeoPackage_Compare:result: OK, file size equalstest started at: 2023 12 18 : 19.35.34duration: 0d 0h 2m 40sHighest CommitCharge: 4558[MB] | description: t060_Storage_BAGSnapshot_Utrecht_GeoPackage_Compare:result: OK, file size equalstest started at: 2023 12 05 : 19.33.16duration: 0d 0h 2m 42sHighest CommitCharge: 4506[MB] | description: t060_Storage_BAGSnapshot_Utrecht_GeoPackage_Compare:result: OK, file size equalstest started at: 2023 11 08 : 19.42.55duration: 0d 0h 2m 41sHighest CommitCharge: 4536[MB] | description: t060_Storage_BAGSnapshot_Utrecht_GeoPackage_Compare:result: OK, file size equalstest started at: 2023 11 03 : 19.52.35duration: 0d 0h 2m 43sHighest CommitCharge: 4780[MB] | description: t060_Storage_BAGSnapshot_Utrecht_GeoPackage_Compare:result: OK, file size equalstest started at: 2023 10 20 : 17.30.49duration: 0d 0h 2m 42sHighest CommitCharge: 4515[MB] | description: t060_Storage_BAGSnapshot_Utrecht_GeoPackage_Compare:result: OK, file size equalstest started at: 2023 10 17 : 18.36.36duration: 0d 0h 2m 40sHighest CommitCharge: Not (Yet) Measured | description: t060_Storage_BAGSnapshot_Utrecht_GeoPackage_Compare:result: OK, file size equalstest started at: 2023 10 13 : 15.04.16duration: 0d 0h 2m 41sHighest CommitCharge: Not (Yet) Measured | description: t060_Storage_BAGSnapshot_Utrecht_GeoPackage_Compare:result: OK, file size equalstest started at: 2023 09 01 : 15.10.35duration: 0d 0h 2m 54sHighest CommitCharge: Not (Yet) Measured | description: t060_Storage_BAGSnapshot_Utrecht_GeoPackage_Compare:result: OK, file size equalstest started at: 2023 08 25 : 13.29.23duration: 0d 0h 2m 49sHighest CommitCharge: Not (Yet) Measured
t100 network connect | description: connect pc6 points toroad network (NL/BE/GE)size indication: 1.902.788 connectionsresult: OKtest started at: 2024 01 04 : 17.17.54duration: 0d 0h 0m 9sHighest CommitCharge: 486[MB] | description: connect pc6 points toroad network (NL/BE/GE)size indication: 1.902.788 connectionsresult: OKtest started at: 2023 12 18 : 17.19.06duration: 0d 0h 0m 11sHighest CommitCharge: 493[MB] | description: connect pc6 points toroad network (NL/BE/GE)size indication: 1.902.788 connectionsresult: OKtest started at: 2023 12 05 : 16.41.47duration: 0d 0h 0m 12sHighest CommitCharge: 490[MB] | description: connect pc6 points toroad network (NL/BE/GE)size indication: 1.902.788 connectionsresult: OKtest started at: 2023 11 08 : 17.27.44duration: 0d 0h 0m 12sHighest CommitCharge: 491[MB] | description: connect pc6 points toroad network (NL/BE/GE)size indication: 1.902.788 connectionsresult: OKtest started at: 2023 11 03 : 17.33.56duration: 0d 0h 0m 9sHighest CommitCharge: 585[MB] | description: connect pc6 points toroad network (NL/BE/GE)size indication: 1.902.788 connectionsresult: OKtest started at: 2023 10 20 : 15.20.11duration: 0d 0h 0m 11sHighest CommitCharge: 491[MB] | description: connect pc6 points toroad network (NL/BE/GE)size indication: 1.902.788 connectionsresult: OKtest started at: 2023 10 17 : 15.52.28duration: 0d 0h 0m 11sHighest CommitCharge: 350[MB] | description: connect pc6 points toroad network (NL/BE/GE)size indication: 1.902.788 connectionsresult: OKtest started at: 2023 10 13 : 13.49.54duration: 0d 0h 0m 13sHighest CommitCharge: Not (Yet) Measured | description: connect pc6 points toroad network (NL/BE/GE)size indication: 1.902.788 connectionsresult: OKtest started at: 2023 09 01 : 13.25.56duration: 0d 0h 0m 12sHighest CommitCharge: Not (Yet) Measured | description: connect pc6 points toroad network (NL/BE/GE)size indication: 1.902.788 connectionsresult: OKtest started at: 2023 08 25 : 11.41.56duration: 0d 0h 0m 10sHighest CommitCharge: Not (Yet) Measured
t101 network od pc4 dense | description: OD PC4 dense matrix withroad network (NL/BE/GE)size indication: 16.532.356 impedances & alt impedances,1.017.847 nodesmantis : issueresult: OKtest started at: 2024 01 04 : 17.18.03duration: 0d 0h 2m 57sHighest CommitCharge: 1579[MB] | description: OD PC4 dense matrix withroad network (NL/BE/GE)size indication: 16.532.356 impedances & alt impedances,1.017.847 nodesmantis : issueresult: OKtest started at: 2023 12 18 : 17.19.17duration: 0d 0h 2m 57sHighest CommitCharge: 1576[MB] | description: OD PC4 dense matrix withroad network (NL/BE/GE)size indication: 16.532.356 impedances & alt impedances,1.017.847 nodesmantis : issueresult: OKtest started at: 2023 12 05 : 16.41.59duration: 0d 0h 2m 55sHighest CommitCharge: 1575[MB] | description: OD PC4 dense matrix withroad network (NL/BE/GE)size indication: 16.532.356 impedances & alt impedances,1.017.847 nodesmantis : issueresult: OKtest started at: 2023 11 08 : 17.27.56duration: 0d 0h 2m 57sHighest CommitCharge: 1578[MB] | description: OD PC4 dense matrix withroad network (NL/BE/GE)size indication: 16.532.356 impedances & alt impedances,1.017.847 nodesmantis : issueresult: OKtest started at: 2023 11 03 : 17.34.06duration: 0d 0h 3m 0sHighest CommitCharge: 1576[MB] | description: OD PC4 dense matrix withroad network (NL/BE/GE)size indication: 16.532.356 impedances & alt impedances,1.017.847 nodesmantis : issueresult: OKtest started at: 2023 10 20 : 15.20.22duration: 0d 0h 2m 53sHighest CommitCharge: 1575[MB] | description: OD PC4 dense matrix withroad network (NL/BE/GE)size indication: 16.532.356 impedances & alt impedances,1.017.847 nodesmantis : issueresult: OKtest started at: 2023 10 17 : 15.52.39duration: 0d 0h 2m 58sHighest CommitCharge: 634[MB] | description: OD PC4 dense matrix withroad network (NL/BE/GE)size indication: 16.532.356 impedances & alt impedances,1.017.847 nodesmantis : issueresult: OKtest started at: 2023 10 13 : 13.50.07duration: 0d 0h 2m 56sHighest CommitCharge: Not (Yet) Measured | description: OD PC4 dense matrix withroad network (NL/BE/GE)size indication: 16.532.356 impedances & alt impedances,1.017.847 nodesmantis : issueresult: OKtest started at: 2023 09 01 : 13.26.08duration: 0d 0h 2m 55sHighest CommitCharge: Not (Yet) Measured | description: OD PC4 dense matrix withroad network (NL/BE/GE)size indication: 16.532.356 impedances & alt impedances,1.017.847 nodesmantis : issueresult: OKtest started at: 2023 08 25 : 11.42.06duration: 0d 0h 3m 3sHighest CommitCharge: Not (Yet) Measured
t102 network od pc6 sparse | description: OD PC6 sparse matrix withroad network (NL/BE/GE)size indication: 7.812.332 impedances & alt impedances ,1.907.695 nodesmantis : issueresult: OKtest started at: 2024 01 04 : 17.20.60duration: 0d 0h 0m 15sHighest CommitCharge: 431[MB] | description: OD PC6 sparse matrix withroad network (NL/BE/GE)size indication: 7.812.332 impedances & alt impedances ,1.907.695 nodesmantis : issueresult: OKtest started at: 2023 12 18 : 17.22.14duration: 0d 0h 0m 16sHighest CommitCharge: 427[MB] | description: OD PC6 sparse matrix withroad network (NL/BE/GE)size indication: 7.812.332 impedances & alt impedances ,1.907.695 nodesmantis : issueresult: OKtest started at: 2023 12 05 : 16.44.55duration: 0d 0h 0m 14sHighest CommitCharge: 507[MB] | description: OD PC6 sparse matrix withroad network (NL/BE/GE)size indication: 7.812.332 impedances & alt impedances ,1.907.695 nodesmantis : issueresult: OKtest started at: 2023 11 08 : 17.30.53duration: 0d 0h 0m 15sHighest CommitCharge: 429[MB] | description: OD PC6 sparse matrix withroad network (NL/BE/GE)size indication: 7.812.332 impedances & alt impedances ,1.907.695 nodesmantis : issueresult: OKtest started at: 2023 11 03 : 17.37.06duration: 0d 0h 0m 15sHighest CommitCharge: 427[MB] | description: OD PC6 sparse matrix withroad network (NL/BE/GE)size indication: 7.812.332 impedances & alt impedances ,1.907.695 nodesmantis : issueresult: OKtest started at: 2023 10 20 : 15.23.15duration: 0d 0h 0m 15sHighest CommitCharge: 507[MB] | description: OD PC6 sparse matrix withroad network (NL/BE/GE)size indication: 7.812.332 impedances & alt impedances ,1.907.695 nodesmantis : issueresult: OKtest started at: 2023 10 17 : 15.55.37duration: 0d 0h 0m 17sHighest CommitCharge: 386[MB] | description: OD PC6 sparse matrix withroad network (NL/BE/GE)size indication: 7.812.332 impedances & alt impedances ,1.907.695 nodesmantis : issueresult: OKtest started at: 2023 10 13 : 13.53.03duration: 0d 0h 0m 18sHighest CommitCharge: Not (Yet) Measured | description: OD PC6 sparse matrix withroad network (NL/BE/GE)size indication: 7.812.332 impedances & alt impedances ,1.907.695 nodesmantis : issueresult: OKtest started at: 2023 09 01 : 13.29.03duration: 0d 0h 0m 18sHighest CommitCharge: Not (Yet) Measured | description: OD PC6 sparse matrix withroad network (NL/BE/GE)size indication: 7.812.332 impedances & alt impedances ,1.907.695 nodesmantis : issueresult: OKtest started at: 2023 08 25 : 11.45.09duration: 0d 0h 0m 16sHighest CommitCharge: Not (Yet) Measured
t151 conversie bl rd test | description: Conversion Belgium to RD Coordinets for Belgium municipalitiessize indication: number of polygons :300, number of coordinates:876451result: testresult is OK, duration should also be a few seconds !test started at: 2024 01 04 : 17.21.15duration: 0d 0h 0m 0sHighest CommitCharge: 24[MB] | description: Conversion Belgium to RD Coordinets for Belgium municipalitiessize indication: number of polygons :300, number of coordinates:876451result: testresult is OK, duration should also be a few seconds !test started at: 2023 12 18 : 17.22.30duration: 0d 0h 0m 1sHighest CommitCharge: 23[MB] | description: Conversion Belgium to RD Coordinets for Belgium municipalitiessize indication: number of polygons :300, number of coordinates:876451result: testresult is OK, duration should also be a few seconds !test started at: 2023 12 05 : 16.45.09duration: 0d 0h 0m 1sHighest CommitCharge: 23[MB] | description: Conversion Belgium to RD Coordinets for Belgium municipalitiessize indication: number of polygons :300, number of coordinates:876451result: testresult is OK, duration should also be a few seconds !test started at: 2023 11 08 : 17.31.08duration: 0d 0h 0m 1sHighest CommitCharge: 23[MB] | description: Conversion Belgium to RD Coordinets for Belgium municipalitiessize indication: number of polygons :300, number of coordinates:876451result: testresult is OK, duration should also be a few seconds !test started at: 2023 11 03 : 17.37.21duration: 0d 0h 0m 1sHighest CommitCharge: 23[MB] | description: Conversion Belgium to RD Coordinets for Belgium municipalitiessize indication: number of polygons :300, number of coordinates:876451result: testresult is OK, duration should also be a few seconds !test started at: 2023 10 20 : 15.23.30duration: 0d 0h 0m 1sHighest CommitCharge: 24[MB] | description: Conversion Belgium to RD Coordinets for Belgium municipalitiessize indication: number of polygons :300, number of coordinates:876451result: testresult is OK, duration should also be a few seconds !test started at: 2023 10 17 : 15.55.54duration: 0d 0h 0m 0sHighest CommitCharge: 24[MB] | description: Conversion Belgium to RD Coordinets for Belgium municipalitiessize indication: number of polygons :300, number of coordinates:876451result: testresult is OK, duration should also be a few seconds !test started at: 2023 10 13 : 13.53.21duration: 0d 0h 0m 1sHighest CommitCharge: Not (Yet) Measured | description: Conversion Belgium to RD Coordinets for Belgium municipalitiessize indication: number of polygons :300, number of coordinates:876451result: testresult is OK, duration should also be a few seconds !test started at: 2023 09 01 : 13.29.21duration: 0d 0h 0m 1sHighest CommitCharge: Not (Yet) Measured | description: Conversion Belgium to RD Coordinets for Belgium municipalitiessize indication: number of polygons :300, number of coordinates:876451result: testresult is OK, duration should also be a few seconds !test started at: 2023 08 25 : 11.45.25duration: 0d 0h 0m 0sHighest CommitCharge: Not (Yet) Measured
t1630 expandtest C1C2 | description: RSLight 2020 expanding test , https://pbl.sliksvn.com/ruimtescanner/PBL/ProjDir/branches/RSLight_2020, revision: 6517mantis : issueresult: OKtest started at: 2024 01 04 : 17.15.34duration: 0d 0h 0m 23sHighest CommitCharge: Not Measured | description: RSLight 2020 expanding test , https://pbl.sliksvn.com/ruimtescanner/PBL/ProjDir/branches/RSLight_2020, revision: 6517mantis : issueresult: OKtest started at: 2023 12 19 : 09.01.35duration: 0d 0h 0m 25sHighest CommitCharge: 398[MB] | description: RSLight 2020 expanding test , https://pbl.sliksvn.com/ruimtescanner/PBL/ProjDir/branches/RSLight_2020, revision: 6517mantis : issueresult: OKtest started at: 2023 12 05 : 16.39.26duration: 0d 0h 0m 22sHighest CommitCharge: 416[MB] | description: RSLight 2020 expanding test , https://pbl.sliksvn.com/ruimtescanner/PBL/ProjDir/branches/RSLight_2020, revision: 6517mantis : issueresult: OKtest started at: 2023 11 08 : 17.25.28duration: 0d 0h 0m 23sHighest CommitCharge: 420[MB] | description: RSLight 2020 expanding test , https://pbl.sliksvn.com/ruimtescanner/PBL/ProjDir/branches/RSLight_2020, revision: 6517mantis : issueresult: OKtest started at: 2023 11 03 : 17.31.47duration: 0d 0h 0m 23sHighest CommitCharge: 417[MB] | description: RSLight 2020 expanding test , https://pbl.sliksvn.com/ruimtescanner/PBL/ProjDir/branches/RSLight_2020, revision: 6517mantis : issueresult: OKtest started at: 2023 10 20 : 15.18.12duration: 0d 0h 0m 23sHighest CommitCharge: 417[MB] |   |   |   |  
t1630 expandtest C1S2 | description: RSLight 2020 expanding test , https://pbl.sliksvn.com/ruimtescanner/PBL/ProjDir/branches/RSLight_2020, revision: 6517mantis : issueresult: OKtest started at: 2024 01 04 : 17.16.00duration: 0d 0h 0m 20sHighest CommitCharge: Not Measured | description: RSLight 2020 expanding test , https://pbl.sliksvn.com/ruimtescanner/PBL/ProjDir/branches/RSLight_2020, revision: 6517mantis : issueresult: OKtest started at: 2023 12 19 : 09.02.02duration: 0d 0h 0m 20sHighest CommitCharge: 350[MB] | description: RSLight 2020 expanding test , https://pbl.sliksvn.com/ruimtescanner/PBL/ProjDir/branches/RSLight_2020, revision: 6517mantis : issueresult: OKtest started at: 2023 12 05 : 16.39.52duration: 0d 0h 0m 21sHighest CommitCharge: 414[MB] | description: RSLight 2020 expanding test , https://pbl.sliksvn.com/ruimtescanner/PBL/ProjDir/branches/RSLight_2020, revision: 6517mantis : issueresult: OKtest started at: 2023 11 08 : 17.25.54duration: 0d 0h 0m 21sHighest CommitCharge: 421[MB] | description: RSLight 2020 expanding test , https://pbl.sliksvn.com/ruimtescanner/PBL/ProjDir/branches/RSLight_2020, revision: 6517mantis : issueresult: OKtest started at: 2023 11 03 : 17.32.13duration: 0d 0h 0m 22sHighest CommitCharge: 418[MB] | description: RSLight 2020 expanding test , https://pbl.sliksvn.com/ruimtescanner/PBL/ProjDir/branches/RSLight_2020, revision: 6517mantis : issueresult: OKtest started at: 2023 10 20 : 15.18.38duration: 0d 0h 0m 22sHighest CommitCharge: 458[MB] |   |   |   |  
t1630 expandtest S1C2 | description: RSLight 2020 expanding test , https://pbl.sliksvn.com/ruimtescanner/PBL/ProjDir/branches/RSLight_2020, revision: 6517mantis : issueresult: OKtest started at: 2024 01 04 : 17.16.23duration: 0d 0h 0m 21sHighest CommitCharge: Not Measured | description: RSLight 2020 expanding test , https://pbl.sliksvn.com/ruimtescanner/PBL/ProjDir/branches/RSLight_2020, revision: 6517mantis : issueresult: OKtest started at: 2023 12 19 : 09.02.25duration: 0d 0h 0m 20sHighest CommitCharge: 353[MB] | description: RSLight 2020 expanding test , https://pbl.sliksvn.com/ruimtescanner/PBL/ProjDir/branches/RSLight_2020, revision: 6517mantis : issueresult: OKtest started at: 2023 12 05 : 16.40.16duration: 0d 0h 0m 22sHighest CommitCharge: 415[MB] | description: RSLight 2020 expanding test , https://pbl.sliksvn.com/ruimtescanner/PBL/ProjDir/branches/RSLight_2020, revision: 6517mantis : issueresult: OKtest started at: 2023 11 08 : 17.26.18duration: 0d 0h 0m 22sHighest CommitCharge: 420[MB] | description: RSLight 2020 expanding test , https://pbl.sliksvn.com/ruimtescanner/PBL/ProjDir/branches/RSLight_2020, revision: 6517mantis : issueresult: OKtest started at: 2023 11 03 : 17.32.38duration: 0d 0h 0m 22sHighest CommitCharge: 459[MB] | description: RSLight 2020 expanding test , https://pbl.sliksvn.com/ruimtescanner/PBL/ProjDir/branches/RSLight_2020, revision: 6517mantis : issueresult: OKtest started at: 2023 10 20 : 15.19.02duration: 0d 0h 0m 21sHighest CommitCharge: 418[MB] |   |   |   |  
t1630 expandtest S1S2 | description: RSLight 2020 expanding test , https://pbl.sliksvn.com/ruimtescanner/PBL/ProjDir/branches/RSLight_2020, revision: 6517mantis : issueresult: OKtest started at: 2024 01 04 : 17.16.47duration: 0d 0h 0m 21sHighest CommitCharge: Not Measured | description: RSLight 2020 expanding test , https://pbl.sliksvn.com/ruimtescanner/PBL/ProjDir/branches/RSLight_2020, revision: 6517mantis : issueresult: OKtest started at: 2023 12 19 : 09.02.48duration: 0d 0h 0m 20sHighest CommitCharge: 354[MB] | description: RSLight 2020 expanding test , https://pbl.sliksvn.com/ruimtescanner/PBL/ProjDir/branches/RSLight_2020, revision: 6517mantis : issueresult: OKtest started at: 2023 12 05 : 16.40.41duration: 0d 0h 0m 21sHighest CommitCharge: 351[MB] | description: RSLight 2020 expanding test , https://pbl.sliksvn.com/ruimtescanner/PBL/ProjDir/branches/RSLight_2020, revision: 6517mantis : issueresult: OKtest started at: 2023 11 08 : 17.26.43duration: 0d 0h 0m 22sHighest CommitCharge: 420[MB] | description: RSLight 2020 expanding test , https://pbl.sliksvn.com/ruimtescanner/PBL/ProjDir/branches/RSLight_2020, revision: 6517mantis : issueresult: OKtest started at: 2023 11 03 : 17.33.02duration: 0d 0h 0m 22sHighest CommitCharge: 418[MB] | description: RSLight 2020 expanding test , https://pbl.sliksvn.com/ruimtescanner/PBL/ProjDir/branches/RSLight_2020, revision: 6517mantis : issueresult: OKtest started at: 2023 10 20 : 15.19.26duration: 0d 0h 0m 21sHighest CommitCharge: 419[MB] |   |   |   |  
t1640 value info | description: compare detail page value info on aggregationsresult: FALSE, not identical to version 14.5.0mantis : issuetest started at: 2024 01 04 : 17.17.11duration: 0d 0h 0m 6sHighest CommitCharge: Not Measured | description: compare detail page value info on aggregationsresult: FALSE, not identical to version 14.5.0mantis : issuetest started at: 2023 12 19 : 09.03.11duration: 0d 0h 0m 6sHighest CommitCharge: 57[MB] | description: compare detail page value info on aggregationsresult: OK, identical to version 14.5.0mantis : issuetest started at: 2023 12 05 : 16.41.05duration: 0d 0h 0m 6sHighest CommitCharge: 57[MB] | description: compare detail page value info on aggregationsresult: OK, identical to version 14.5.0mantis : issuetest started at: 2023 11 08 : 17.27.08duration: 0d 0h 0m 7sHighest CommitCharge: 57[MB] | description: compare detail page value info on aggregationsresult: OK, identical to version 14.5.0mantis : issuetest started at: 2023 11 07 : 11.05.35duration: 0d 0h 0m 6sHighest CommitCharge: 56[MB] |   |   |   |   |  
t1642 value info group by | description: compare detail page statistics info on geometryresult: FALSE, not identical to version 14.5.0mantis : issuetest started at: 2024 01 04 : 17.17.18duration: 0d 0h 0m 13sHighest CommitCharge: Not Measured | description: compare detail page statistics info on geometryresult: FALSE, not identical to version 14.5.0mantis : issuetest started at: 2023 12 19 : 09.03.18duration: 0d 0h 0m 13sHighest CommitCharge: 53[MB] | description: compare detail page statistics info on geometryresult: OK, identical to version 14.5.0mantis : issuetest started at: 2023 12 05 : 16.41.12duration: 0d 0h 0m 13sHighest CommitCharge: 54[MB] | description: compare detail page statistics info on geometryresult: OK, identical to version 14.5.0mantis : issuetest started at: 2023 11 08 : 17.27.15duration: 0d 0h 0m 7sHighest CommitCharge: 53[MB] | description: compare detail page statistics info on geometryresult: OK, identical to version 14.5.0mantis : issuetest started at: 2023 11 06 : 17.00.52duration: 0d 0h 0m 8sHighest CommitCharge: 51[MB] |   |   |   |   |  
t1742 command statistics

<!--EndFragment-->
</body>
</html>
Projects:

RSopen (Jip; https://github.com/ObjectVision/RSopen/tree/Regressietest)
RSLight_ontwikkel3 (Jip) <--- eruit!
Vesta (Maarten) <--- eruit?
Sawec (Maarten) <--- eruit?
LUS_demo (Jip; https://github.com/ObjectVision/LandUseModelling/tree/main)
2UP (Martin)
VALUISA (Martin)
CUS2 Africa (Jip; )
NetworkModel PBL (Jip; https://github.com/ObjectVision/NetworkModel_PBL/tree/RegressieTest)
NetworkModel EU (Jip; https://github.com/ObjectVision/NetworkModel_EU/tree/RegressieTest)
Overig:

Operatortest (Martin)
Nog toevoegen:

Hestia (Maarten) https://github.com/ObjectVision/GeoDMS/issues/542GeoDMS performance
test results
versions:
14.8.0...13.0.2
version: 14.8.0
build: Release
platform: x64
multi tasking: S1S2S3
operating system: Windows 10
computername: OVSRV05
version: 14.7.1
build: Release
platform: x64
multi tasking: S1S2S3
operating system: Windows 10
computername: OVSRV05
version: 14.7.0
build: Release
platform: x64
multi tasking: S1S2S3
operating system: Windows 10
computername: OVSRV05
version: 14.6.0
build: Release
platform: x64
multi tasking: S1S2S3
operating system: Windows 10
computername: OVSRV05
version: 14.5.0
build: Release
platform: x64
multi tasking: S1S2S3
operating system: Windows 10
computername: OVSRV05
version: 14.4.2
build: Release
platform: x64
multi tasking: S1S2S3
operating system: Windows 10
computername: OVSRV05
version: 14.4.0
build: Release
platform: x64
multi tasking: S1S2S3
operating system: Windows 10
computername: OVSRV05
version: 14.3.2
build: Release
platform: x64
multi tasking: S1S2S3
operating system: Windows 10
computername: OVSRV05
version: 13.3.1
build: Release
platform: x64
multi tasking: S1S2S3
operating system: Windows 10
computername: OVSRV05
version: 13.0.2
build: Release
platform: x64
multi tasking: S1S2S3
operating system: Windows 10
computername: OVSRV05
t010 operator test C1C2C3
description: operator test
size indication: number unique tests: 1292
result: OK
test started at: 2024 01 04 : 17.17.32
duration: 0d 0h 0m 3s
Highest CommitCharge: 24[MB]	description: operator test
size indication: number unique tests: 1292
result: OK
test started at: 2023 12 18 : 17.18.43
duration: 0d 0h 0m 3s
Highest CommitCharge: 23[MB]	description: operator test
size indication: number unique tests: 1292
result: OK
test started at: 2023 12 05 : 16.41.26
duration: 0d 0h 0m 3s
Highest CommitCharge: 23[MB]	description: operator test
size indication: number unique tests: 1275
result: OK
test started at: 2023 11 08 : 17.27.23
duration: 0d 0h 0m 3s
Highest CommitCharge: 23[MB]	description: operator test
size indication: number unique tests: 1275
result: OK
test started at: 2023 11 03 : 17.33.34
duration: 0d 0h 0m 3s
Highest CommitCharge: 23[MB]	description: operator test
size indication: number unique tests: 1275
result: OK
test started at: 2023 10 20 : 15.19.51
duration: 0d 0h 0m 3s
Highest CommitCharge: 24[MB]	description: operator test
size indication: number unique tests: 1275
result: OK
test started at: 2023 10 17 : 15.52.04
duration: 0d 0h 0m 4s
Highest CommitCharge: 24[MB]	description: operator test
size indication: number unique tests: 1275
result: OK
test started at: 2023 10 13 : 13.49.29
duration: 0d 0h 0m 4s
Highest CommitCharge: Not (Yet) Measured	description: operator test
size indication: number unique tests: 1243
result: False
test started at: 2023 09 13 : 10.05.37
duration: 0d 0h 0m 3s
Highest CommitCharge: Not (Yet) Measured	description: operator test
size indication: number unique tests: 1243
result: OK
test started at: 2023 08 25 : 11.41.35
duration: 0d 0h 0m 3s
Highest CommitCharge: Not (Yet) Measured
t010 operator test C1C2S3
description: operator test
size indication: number unique tests: 1292
result: OK
test started at: 2024 01 04 : 17.17.42
duration: 0d 0h 0m 3s
Highest CommitCharge: 24[MB]	description: operator test
size indication: number unique tests: 1292
result: OK
test started at: 2023 12 18 : 17.18.56
duration: 0d 0h 0m 3s
Highest CommitCharge: 23[MB]	description: operator test
size indication: number unique tests: 1292
result: OK
test started at: 2023 12 05 : 16.41.36
duration: 0d 0h 0m 4s
Highest CommitCharge: 23[MB]	description: operator test
size indication: number unique tests: 1275
result: OK
test started at: 2023 11 08 : 17.27.33
duration: 0d 0h 0m 4s
Highest CommitCharge: 23[MB]	description: operator test
size indication: number unique tests: 1275
result: OK
test started at: 2023 11 03 : 17.33.44
duration: 0d 0h 0m 4s
Highest CommitCharge: 23[MB]	description: operator test
size indication: number unique tests: 1275
result: OK
test started at: 2023 10 20 : 15.20.01
duration: 0d 0h 0m 3s
Highest CommitCharge: 24[MB]	description: operator test
size indication: number unique tests: 1275
result: OK
test started at: 2023 10 17 : 15.52.16
duration: 0d 0h 0m 4s
Highest CommitCharge: 24[MB]	description: operator test
size indication: number unique tests: 1275
result: OK
test started at: 2023 10 13 : 13.49.41
duration: 0d 0h 0m 4s
Highest CommitCharge: Not (Yet) Measured	description: operator test
size indication: number unique tests: 1243
result: False
test started at: 2023 09 13 : 10.05.47
duration: 0d 0h 0m 4s
Highest CommitCharge: Not (Yet) Measured	description: operator test
size indication: number unique tests: 1243
result: OK
test started at: 2023 08 25 : 11.41.45
duration: 0d 0h 0m 3s
Highest CommitCharge: Not (Yet) Measured
t010 operator test C1S2C3
description: operator test
size indication: number unique tests: 1292
result: OK
test started at: 2024 01 04 : 17.17.39
duration: 0d 0h 0m 3s
Highest CommitCharge: 24[MB]	description: operator test
size indication: number unique tests: 1292
result: OK
test started at: 2023 12 18 : 17.18.52
duration: 0d 0h 0m 4s
Highest CommitCharge: 23[MB]	description: operator test
size indication: number unique tests: 1292
result: OK
test started at: 2023 12 05 : 16.41.33
duration: 0d 0h 0m 3s
Highest CommitCharge: 23[MB]	description: operator test
size indication: number unique tests: 1275
result: OK
test started at: 2023 11 08 : 17.27.30
duration: 0d 0h 0m 3s
Highest CommitCharge: 23[MB]	description: operator test
size indication: number unique tests: 1275
result: OK
test started at: 2023 11 03 : 17.33.41
duration: 0d 0h 0m 3s
Highest CommitCharge: 23[MB]	description: operator test
size indication: number unique tests: 1275
result: OK
test started at: 2023 10 20 : 15.19.59
duration: 0d 0h 0m 2s
Highest CommitCharge: 24[MB]	description: operator test
size indication: number unique tests: 1275
result: OK
test started at: 2023 10 17 : 15.52.13
duration: 0d 0h 0m 3s
Highest CommitCharge: 24[MB]	description: operator test
size indication: number unique tests: 1275
result: OK
test started at: 2023 10 13 : 13.49.38
duration: 0d 0h 0m 3s
Highest CommitCharge: Not (Yet) Measured	description: operator test
size indication: number unique tests: 1243
result: False
test started at: 2023 09 13 : 10.05.44
duration: 0d 0h 0m 3s
Highest CommitCharge: Not (Yet) Measured	description: operator test
size indication: number unique tests: 1243
result: OK
test started at: 2023 08 25 : 11.41.42
duration: 0d 0h 0m 3s
Highest CommitCharge: Not (Yet) Measured
t010 operator test C1S2S3
description: operator test
size indication: number unique tests: 1292
result: OK
test started at: 2024 01 04 : 17.17.51
duration: 0d 0h 0m 3s
Highest CommitCharge: 24[MB]	description: operator test
size indication: number unique tests: 1292
result: OK
test started at: 2023 12 18 : 17.19.03
duration: 0d 0h 0m 3s
Highest CommitCharge: 23[MB]	description: operator test
size indication: number unique tests: 1292
result: OK
test started at: 2023 12 05 : 16.41.44
duration: 0d 0h 0m 3s
Highest CommitCharge: 23[MB]	description: operator test
size indication: number unique tests: 1275
result: OK
test started at: 2023 11 08 : 17.27.41
duration: 0d 0h 0m 3s
Highest CommitCharge: 23[MB]	description: operator test
size indication: number unique tests: 1275
result: OK
test started at: 2023 11 03 : 17.33.53
duration: 0d 0h 0m 3s
Highest CommitCharge: 23[MB]	description: operator test
size indication: number unique tests: 1275
result: OK
test started at: 2023 10 20 : 15.20.08
duration: 0d 0h 0m 3s
Highest CommitCharge: 24[MB]	description: operator test
size indication: number unique tests: 1275
result: OK
test started at: 2023 10 17 : 15.52.25
duration: 0d 0h 0m 3s
Highest CommitCharge: 24[MB]	description: operator test
size indication: number unique tests: 1275
result: OK
test started at: 2023 10 13 : 13.49.51
duration: 0d 0h 0m 3s
Highest CommitCharge: Not (Yet) Measured	description: operator test
size indication: number unique tests: 1243
result: False
test started at: 2023 09 13 : 10.05.55
duration: 0d 0h 0m 3s
Highest CommitCharge: Not (Yet) Measured	description: operator test
size indication: number unique tests: 1243
result: OK
test started at: 2023 08 25 : 11.41.53
duration: 0d 0h 0m 3s
Highest CommitCharge: Not (Yet) Measured
t010 operator test S1C2C3
description: operator test
size indication: number unique tests: 1292
result: OK
test started at: 2024 01 04 : 17.17.35
duration: 0d 0h 0m 2s
Highest CommitCharge: 24[MB]	description: operator test
size indication: number unique tests: 1292
result: OK
test started at: 2023 12 18 : 17.18.47
duration: 0d 0h 0m 2s
Highest CommitCharge: 23[MB]	description: operator test
size indication: number unique tests: 1292
result: OK
test started at: 2023 12 05 : 16.41.29
duration: 0d 0h 0m 2s
Highest CommitCharge: 23[MB]	description: operator test
size indication: number unique tests: 1275
result: OK
test started at: 2023 11 08 : 17.27.26
duration: 0d 0h 0m 2s
Highest CommitCharge: 23[MB]	description: operator test
size indication: number unique tests: 1275
result: OK
test started at: 2023 11 03 : 17.33.37
duration: 0d 0h 0m 2s
Highest CommitCharge: 23[MB]	description: operator test
size indication: number unique tests: 1275
result: OK
test started at: 2023 10 20 : 15.19.54
duration: 0d 0h 0m 2s
Highest CommitCharge: 24[MB]	description: operator test
size indication: number unique tests: 1275
result: OK
test started at: 2023 10 17 : 15.52.08
duration: 0d 0h 0m 2s
Highest CommitCharge: 24[MB]	description: operator test
size indication: number unique tests: 1275
result: OK
test started at: 2023 10 13 : 13.49.33
duration: 0d 0h 0m 2s
Highest CommitCharge: Not (Yet) Measured	description: operator test
size indication: number unique tests: 1243
result: False
test started at: 2023 09 13 : 10.05.40
duration: 0d 0h 0m 2s
Highest CommitCharge: Not (Yet) Measured	description: operator test
size indication: number unique tests: 1243
result: OK
test started at: 2023 08 25 : 11.41.38
duration: 0d 0h 0m 2s
Highest CommitCharge: Not (Yet) Measured
t010 operator test S1C2S3
description: operator test
size indication: number unique tests: 1292
result: OK
test started at: 2024 01 04 : 17.17.46
duration: 0d 0h 0m 2s
Highest CommitCharge: 24[MB]	description: operator test
size indication: number unique tests: 1292
result: OK
test started at: 2023 12 18 : 17.18.59
duration: 0d 0h 0m 1s
Highest CommitCharge: 23[MB]	description: operator test
size indication: number unique tests: 1292
result: OK
test started at: 2023 12 05 : 16.41.40
duration: 0d 0h 0m 2s
Highest CommitCharge: 23[MB]	description: operator test
size indication: number unique tests: 1275
result: OK
test started at: 2023 11 08 : 17.27.37
duration: 0d 0h 0m 2s
Highest CommitCharge: 23[MB]	description: operator test
size indication: number unique tests: 1275
result: OK
test started at: 2023 11 03 : 17.33.48
duration: 0d 0h 0m 3s
Highest CommitCharge: 23[MB]	description: operator test
size indication: number unique tests: 1275
result: OK
test started at: 2023 10 20 : 15.20.04
duration: 0d 0h 0m 2s
Highest CommitCharge: 24[MB]	description: operator test
size indication: number unique tests: 1275
result: OK
test started at: 2023 10 17 : 15.52.20
duration: 0d 0h 0m 2s
Highest CommitCharge: 24[MB]	description: operator test
size indication: number unique tests: 1275
result: OK
test started at: 2023 10 13 : 13.49.45
duration: 0d 0h 0m 2s
Highest CommitCharge: Not (Yet) Measured	description: operator test
size indication: number unique tests: 1243
result: False
test started at: 2023 09 13 : 10.05.51
duration: 0d 0h 0m 2s
Highest CommitCharge: Not (Yet) Measured	description: operator test
size indication: number unique tests: 1243
result: OK
test started at: 2023 08 25 : 11.41.48
duration: 0d 0h 0m 3s
Highest CommitCharge: Not (Yet) Measured
t010 operator test S1S2C3
description: operator test
size indication: number unique tests: 1292
result: OK
test started at: 2024 01 04 : 17.17.37
duration: 0d 0h 0m 2s
Highest CommitCharge: 24[MB]	description: operator test
size indication: number unique tests: 1292
result: OK
test started at: 2023 12 18 : 17.18.49
duration: 0d 0h 0m 3s
Highest CommitCharge: 23[MB]	description: operator test
size indication: number unique tests: 1292
result: OK
test started at: 2023 12 05 : 16.41.31
duration: 0d 0h 0m 2s
Highest CommitCharge: 23[MB]	description: operator test
size indication: number unique tests: 1275
result: OK
test started at: 2023 11 08 : 17.27.28
duration: 0d 0h 0m 2s
Highest CommitCharge: 23[MB]	description: operator test
size indication: number unique tests: 1275
result: OK
test started at: 2023 11 03 : 17.33.39
duration: 0d 0h 0m 2s
Highest CommitCharge: 23[MB]	description: operator test
size indication: number unique tests: 1275
result: OK
test started at: 2023 10 20 : 15.19.56
duration: 0d 0h 0m 2s
Highest CommitCharge: 24[MB]	description: operator test
size indication: number unique tests: 1275
result: OK
test started at: 2023 10 17 : 15.52.10
duration: 0d 0h 0m 3s
Highest CommitCharge: 24[MB]	description: operator test
size indication: number unique tests: 1275
result: OK
test started at: 2023 10 13 : 13.49.35
duration: 0d 0h 0m 3s
Highest CommitCharge: Not (Yet) Measured	description: operator test
size indication: number unique tests: 1243
result: False
test started at: 2023 09 13 : 10.05.42
duration: 0d 0h 0m 2s
Highest CommitCharge: Not (Yet) Measured	description: operator test
size indication: number unique tests: 1243
result: OK
test started at: 2023 08 25 : 11.41.40
duration: 0d 0h 0m 2s
Highest CommitCharge: Not (Yet) Measured
t010 operator test S1S2S3
description: operator test
size indication: number unique tests: 1292
result: OK
test started at: 2024 01 04 : 17.17.48
duration: 0d 0h 0m 3s
Highest CommitCharge: 24[MB]	description: operator test
size indication: number unique tests: 1292
result: OK
test started at: 2023 12 18 : 17.19.00
duration: 0d 0h 0m 2s
Highest CommitCharge: 23[MB]	description: operator test
size indication: number unique tests: 1292
result: OK
test started at: 2023 12 05 : 16.41.42
duration: 0d 0h 0m 2s
Highest CommitCharge: 23[MB]	description: operator test
size indication: number unique tests: 1275
result: OK
test started at: 2023 11 08 : 17.27.39
duration: 0d 0h 0m 2s
Highest CommitCharge: 23[MB]	description: operator test
size indication: number unique tests: 1275
result: OK
test started at: 2023 11 03 : 17.33.51
duration: 0d 0h 0m 2s
Highest CommitCharge: 23[MB]	description: operator test
size indication: number unique tests: 1275
result: OK
test started at: 2023 10 20 : 15.20.06
duration: 0d 0h 0m 2s
Highest CommitCharge: 24[MB]	description: operator test
size indication: number unique tests: 1275
result: OK
test started at: 2023 10 17 : 15.52.22
duration: 0d 0h 0m 3s
Highest CommitCharge: 24[MB]	description: operator test
size indication: number unique tests: 1275
result: OK
test started at: 2023 10 13 : 13.49.47
duration: 0d 0h 0m 4s
Highest CommitCharge: Not (Yet) Measured	description: operator test
size indication: number unique tests: 1243
result: False
test started at: 2023 09 13 : 10.05.53
duration: 0d 0h 0m 2s
Highest CommitCharge: Not (Yet) Measured	description: operator test
size indication: number unique tests: 1243
result: OK
test started at: 2023 08 25 : 11.41.51
duration: 0d 0h 0m 2s
Highest CommitCharge: Not (Yet) Measured
t050 Storage Write Shape Polygon Folder Compare
description: t050_Storage_Write_Shape_Polygon_Folder_Compare:
result: Ok, all files are identical
test started at: 2024 01 04 : 19.32.38
duration: 0d 0h 0m 0s
Highest CommitCharge: 24[MB]	description: t050_Storage_Write_Shape_Polygon_Folder_Compare:
result: Ok, all files are identical
test started at: 2023 12 18 : 19.35.34
duration: 0d 0h 0m 0s
Highest CommitCharge: 23[MB]	description: t050_Storage_Write_Shape_Polygon_Folder_Compare:
result: Ok, all files are identical
test started at: 2023 12 05 : 19.33.15
duration: 0d 0h 0m 1s
Highest CommitCharge: 23[MB]	description: t050_Storage_Write_Shape_Polygon_Folder_Compare:
result: Ok, all files are identical
test started at: 2023 11 08 : 19.42.55
duration: 0d 0h 0m 0s
Highest CommitCharge: 23[MB]	description: t050_Storage_Write_Shape_Polygon_Folder_Compare:
result: Ok, all files are identical
test started at: 2023 11 03 : 19.52.35
duration: 0d 0h 0m 0s
Highest CommitCharge: 23[MB]	description: t050_Storage_Write_Shape_Polygon_Folder_Compare:
result: Ok, all files are identical
test started at: 2023 10 20 : 17.30.48
duration: 0d 0h 0m 1s
Highest CommitCharge: 24[MB]	description: t050_Storage_Write_Shape_Polygon_Folder_Compare:
result: Ok, all files are identical
test started at: 2023 10 17 : 18.36.36
duration: 0d 0h 0m 0s
Highest CommitCharge: Not (Yet) Measured	description: t050_Storage_Write_Shape_Polygon_Folder_Compare:
result: Ok, all files are identical
test started at: 2023 10 13 : 15.04.16
duration: 0d 0h 0m 0s
Highest CommitCharge: Not (Yet) Measured	description: t050_Storage_Write_Shape_Polygon_Folder_Compare:
result: Ok, all files are identical
test started at: 2023 09 01 : 15.10.35
duration: 0d 0h 0m 0s
Highest CommitCharge: Not (Yet) Measured	description: t050_Storage_Write_Shape_Polygon_Folder_Compare:
result: Ok, all files are identical
test started at: 2023 08 25 : 13.29.23
duration: 0d 0h 0m 0s
Highest CommitCharge: Not (Yet) Measured
t060 Storage BAGSnapshot Utrecht GeoPackage Compare
description: t060_Storage_BAGSnapshot_Utrecht_GeoPackage_Compare:
result: OK, file size equals
test started at: 2024 01 04 : 19.32.38
duration: 0d 0h 2m 40s
Highest CommitCharge: 4470[MB]	description: t060_Storage_BAGSnapshot_Utrecht_GeoPackage_Compare:
result: OK, file size equals
test started at: 2023 12 18 : 19.35.34
duration: 0d 0h 2m 40s
Highest CommitCharge: 4558[MB]	description: t060_Storage_BAGSnapshot_Utrecht_GeoPackage_Compare:
result: OK, file size equals
test started at: 2023 12 05 : 19.33.16
duration: 0d 0h 2m 42s
Highest CommitCharge: 4506[MB]	description: t060_Storage_BAGSnapshot_Utrecht_GeoPackage_Compare:
result: OK, file size equals
test started at: 2023 11 08 : 19.42.55
duration: 0d 0h 2m 41s
Highest CommitCharge: 4536[MB]	description: t060_Storage_BAGSnapshot_Utrecht_GeoPackage_Compare:
result: OK, file size equals
test started at: 2023 11 03 : 19.52.35
duration: 0d 0h 2m 43s
Highest CommitCharge: 4780[MB]	description: t060_Storage_BAGSnapshot_Utrecht_GeoPackage_Compare:
result: OK, file size equals
test started at: 2023 10 20 : 17.30.49
duration: 0d 0h 2m 42s
Highest CommitCharge: 4515[MB]	description: t060_Storage_BAGSnapshot_Utrecht_GeoPackage_Compare:
result: OK, file size equals
test started at: 2023 10 17 : 18.36.36
duration: 0d 0h 2m 40s
Highest CommitCharge: Not (Yet) Measured	description: t060_Storage_BAGSnapshot_Utrecht_GeoPackage_Compare:
result: OK, file size equals
test started at: 2023 10 13 : 15.04.16
duration: 0d 0h 2m 41s
Highest CommitCharge: Not (Yet) Measured	description: t060_Storage_BAGSnapshot_Utrecht_GeoPackage_Compare:
result: OK, file size equals
test started at: 2023 09 01 : 15.10.35
duration: 0d 0h 2m 54s
Highest CommitCharge: Not (Yet) Measured	description: t060_Storage_BAGSnapshot_Utrecht_GeoPackage_Compare:
result: OK, file size equals
test started at: 2023 08 25 : 13.29.23
duration: 0d 0h 2m 49s
Highest CommitCharge: Not (Yet) Measured
t100 network connect
description: connect pc6 points to
road network (NL/BE/GE)
size indication: 1.902.788 connections
result: OK
test started at: 2024 01 04 : 17.17.54
duration: 0d 0h 0m 9s
Highest CommitCharge: 486[MB]	description: connect pc6 points to
road network (NL/BE/GE)
size indication: 1.902.788 connections
result: OK
test started at: 2023 12 18 : 17.19.06
duration: 0d 0h 0m 11s
Highest CommitCharge: 493[MB]	description: connect pc6 points to
road network (NL/BE/GE)
size indication: 1.902.788 connections
result: OK
test started at: 2023 12 05 : 16.41.47
duration: 0d 0h 0m 12s
Highest CommitCharge: 490[MB]	description: connect pc6 points to
road network (NL/BE/GE)
size indication: 1.902.788 connections
result: OK
test started at: 2023 11 08 : 17.27.44
duration: 0d 0h 0m 12s
Highest CommitCharge: 491[MB]	description: connect pc6 points to
road network (NL/BE/GE)
size indication: 1.902.788 connections
result: OK
test started at: 2023 11 03 : 17.33.56
duration: 0d 0h 0m 9s
Highest CommitCharge: 585[MB]	description: connect pc6 points to
road network (NL/BE/GE)
size indication: 1.902.788 connections
result: OK
test started at: 2023 10 20 : 15.20.11
duration: 0d 0h 0m 11s
Highest CommitCharge: 491[MB]	description: connect pc6 points to
road network (NL/BE/GE)
size indication: 1.902.788 connections
result: OK
test started at: 2023 10 17 : 15.52.28
duration: 0d 0h 0m 11s
Highest CommitCharge: 350[MB]	description: connect pc6 points to
road network (NL/BE/GE)
size indication: 1.902.788 connections
result: OK
test started at: 2023 10 13 : 13.49.54
duration: 0d 0h 0m 13s
Highest CommitCharge: Not (Yet) Measured	description: connect pc6 points to
road network (NL/BE/GE)
size indication: 1.902.788 connections
result: OK
test started at: 2023 09 01 : 13.25.56
duration: 0d 0h 0m 12s
Highest CommitCharge: Not (Yet) Measured	description: connect pc6 points to
road network (NL/BE/GE)
size indication: 1.902.788 connections
result: OK
test started at: 2023 08 25 : 11.41.56
duration: 0d 0h 0m 10s
Highest CommitCharge: Not (Yet) Measured
t101 network od pc4 dense
description: OD PC4 dense matrix with
road network (NL/BE/GE)
size indication: 16.532.356 impedances & alt impedances,
1.017.847 nodes
mantis : [issue](http://mantis.objectvision.nl/view.php?id=1021)
result: OK
test started at: 2024 01 04 : 17.18.03
duration: 0d 0h 2m 57s
Highest CommitCharge: 1579[MB]	description: OD PC4 dense matrix with
road network (NL/BE/GE)
size indication: 16.532.356 impedances & alt impedances,
1.017.847 nodes
mantis : [issue](http://mantis.objectvision.nl/view.php?id=1021)
result: OK
test started at: 2023 12 18 : 17.19.17
duration: 0d 0h 2m 57s
Highest CommitCharge: 1576[MB]	description: OD PC4 dense matrix with
road network (NL/BE/GE)
size indication: 16.532.356 impedances & alt impedances,
1.017.847 nodes
mantis : [issue](http://mantis.objectvision.nl/view.php?id=1021)
result: OK
test started at: 2023 12 05 : 16.41.59
duration: 0d 0h 2m 55s
Highest CommitCharge: 1575[MB]	description: OD PC4 dense matrix with
road network (NL/BE/GE)
size indication: 16.532.356 impedances & alt impedances,
1.017.847 nodes
mantis : [issue](http://mantis.objectvision.nl/view.php?id=1021)
result: OK
test started at: 2023 11 08 : 17.27.56
duration: 0d 0h 2m 57s
Highest CommitCharge: 1578[MB]	description: OD PC4 dense matrix with
road network (NL/BE/GE)
size indication: 16.532.356 impedances & alt impedances,
1.017.847 nodes
mantis : [issue](http://mantis.objectvision.nl/view.php?id=1021)
result: OK
test started at: 2023 11 03 : 17.34.06
duration: 0d 0h 3m 0s
Highest CommitCharge: 1576[MB]	description: OD PC4 dense matrix with
road network (NL/BE/GE)
size indication: 16.532.356 impedances & alt impedances,
1.017.847 nodes
mantis : [issue](http://mantis.objectvision.nl/view.php?id=1021)
result: OK
test started at: 2023 10 20 : 15.20.22
duration: 0d 0h 2m 53s
Highest CommitCharge: 1575[MB]	description: OD PC4 dense matrix with
road network (NL/BE/GE)
size indication: 16.532.356 impedances & alt impedances,
1.017.847 nodes
mantis : [issue](http://mantis.objectvision.nl/view.php?id=1021)
result: OK
test started at: 2023 10 17 : 15.52.39
duration: 0d 0h 2m 58s
Highest CommitCharge: 634[MB]	description: OD PC4 dense matrix with
road network (NL/BE/GE)
size indication: 16.532.356 impedances & alt impedances,
1.017.847 nodes
mantis : [issue](http://mantis.objectvision.nl/view.php?id=1021)
result: OK
test started at: 2023 10 13 : 13.50.07
duration: 0d 0h 2m 56s
Highest CommitCharge: Not (Yet) Measured	description: OD PC4 dense matrix with
road network (NL/BE/GE)
size indication: 16.532.356 impedances & alt impedances,
1.017.847 nodes
mantis : [issue](http://mantis.objectvision.nl/view.php?id=1021)
result: OK
test started at: 2023 09 01 : 13.26.08
duration: 0d 0h 2m 55s
Highest CommitCharge: Not (Yet) Measured	description: OD PC4 dense matrix with
road network (NL/BE/GE)
size indication: 16.532.356 impedances & alt impedances,
1.017.847 nodes
mantis : [issue](http://mantis.objectvision.nl/view.php?id=1021)
result: OK
test started at: 2023 08 25 : 11.42.06
duration: 0d 0h 3m 3s
Highest CommitCharge: Not (Yet) Measured
t102 network od pc6 sparse
description: OD PC6 sparse matrix with
road network (NL/BE/GE)
size indication: 7.812.332 impedances & alt impedances ,
1.907.695 nodes
mantis : [issue](http://mantis.objectvision.nl/view.php?id=1021)
result: OK
test started at: 2024 01 04 : 17.20.60
duration: 0d 0h 0m 15s
Highest CommitCharge: 431[MB]	description: OD PC6 sparse matrix with
road network (NL/BE/GE)
size indication: 7.812.332 impedances & alt impedances ,
1.907.695 nodes
mantis : [issue](http://mantis.objectvision.nl/view.php?id=1021)
result: OK
test started at: 2023 12 18 : 17.22.14
duration: 0d 0h 0m 16s
Highest CommitCharge: 427[MB]	description: OD PC6 sparse matrix with
road network (NL/BE/GE)
size indication: 7.812.332 impedances & alt impedances ,
1.907.695 nodes
mantis : [issue](http://mantis.objectvision.nl/view.php?id=1021)
result: OK
test started at: 2023 12 05 : 16.44.55
duration: 0d 0h 0m 14s
Highest CommitCharge: 507[MB]	description: OD PC6 sparse matrix with
road network (NL/BE/GE)
size indication: 7.812.332 impedances & alt impedances ,
1.907.695 nodes
mantis : [issue](http://mantis.objectvision.nl/view.php?id=1021)
result: OK
test started at: 2023 11 08 : 17.30.53
duration: 0d 0h 0m 15s
Highest CommitCharge: 429[MB]	description: OD PC6 sparse matrix with
road network (NL/BE/GE)
size indication: 7.812.332 impedances & alt impedances ,
1.907.695 nodes
mantis : [issue](http://mantis.objectvision.nl/view.php?id=1021)
result: OK
test started at: 2023 11 03 : 17.37.06
duration: 0d 0h 0m 15s
Highest CommitCharge: 427[MB]	description: OD PC6 sparse matrix with
road network (NL/BE/GE)
size indication: 7.812.332 impedances & alt impedances ,
1.907.695 nodes
mantis : [issue](http://mantis.objectvision.nl/view.php?id=1021)
result: OK
test started at: 2023 10 20 : 15.23.15
duration: 0d 0h 0m 15s
Highest CommitCharge: 507[MB]	description: OD PC6 sparse matrix with
road network (NL/BE/GE)
size indication: 7.812.332 impedances & alt impedances ,
1.907.695 nodes
mantis : [issue](http://mantis.objectvision.nl/view.php?id=1021)
result: OK
test started at: 2023 10 17 : 15.55.37
duration: 0d 0h 0m 17s
Highest CommitCharge: 386[MB]	description: OD PC6 sparse matrix with
road network (NL/BE/GE)
size indication: 7.812.332 impedances & alt impedances ,
1.907.695 nodes
mantis : [issue](http://mantis.objectvision.nl/view.php?id=1021)
result: OK
test started at: 2023 10 13 : 13.53.03
duration: 0d 0h 0m 18s
Highest CommitCharge: Not (Yet) Measured	description: OD PC6 sparse matrix with
road network (NL/BE/GE)
size indication: 7.812.332 impedances & alt impedances ,
1.907.695 nodes
mantis : [issue](http://mantis.objectvision.nl/view.php?id=1021)
result: OK
test started at: 2023 09 01 : 13.29.03
duration: 0d 0h 0m 18s
Highest CommitCharge: Not (Yet) Measured	description: OD PC6 sparse matrix with
road network (NL/BE/GE)
size indication: 7.812.332 impedances & alt impedances ,
1.907.695 nodes
mantis : [issue](http://mantis.objectvision.nl/view.php?id=1021)
result: OK
test started at: 2023 08 25 : 11.45.09
duration: 0d 0h 0m 16s
Highest CommitCharge: Not (Yet) Measured
t151 conversie bl rd test
description: Conversion Belgium to RD Coordinets for Belgium municipalities
size indication: number of polygons :300, number of coordinates:876451
result: testresult is OK, duration should also be a few seconds !
test started at: 2024 01 04 : 17.21.15
duration: 0d 0h 0m 0s
Highest CommitCharge: 24[MB]	description: Conversion Belgium to RD Coordinets for Belgium municipalities
size indication: number of polygons :300, number of coordinates:876451
result: testresult is OK, duration should also be a few seconds !
test started at: 2023 12 18 : 17.22.30
duration: 0d 0h 0m 1s
Highest CommitCharge: 23[MB]	description: Conversion Belgium to RD Coordinets for Belgium municipalities
size indication: number of polygons :300, number of coordinates:876451
result: testresult is OK, duration should also be a few seconds !
test started at: 2023 12 05 : 16.45.09
duration: 0d 0h 0m 1s
Highest CommitCharge: 23[MB]	description: Conversion Belgium to RD Coordinets for Belgium municipalities
size indication: number of polygons :300, number of coordinates:876451
result: testresult is OK, duration should also be a few seconds !
test started at: 2023 11 08 : 17.31.08
duration: 0d 0h 0m 1s
Highest CommitCharge: 23[MB]	description: Conversion Belgium to RD Coordinets for Belgium municipalities
size indication: number of polygons :300, number of coordinates:876451
result: testresult is OK, duration should also be a few seconds !
test started at: 2023 11 03 : 17.37.21
duration: 0d 0h 0m 1s
Highest CommitCharge: 23[MB]	description: Conversion Belgium to RD Coordinets for Belgium municipalities
size indication: number of polygons :300, number of coordinates:876451
result: testresult is OK, duration should also be a few seconds !
test started at: 2023 10 20 : 15.23.30
duration: 0d 0h 0m 1s
Highest CommitCharge: 24[MB]	description: Conversion Belgium to RD Coordinets for Belgium municipalities
size indication: number of polygons :300, number of coordinates:876451
result: testresult is OK, duration should also be a few seconds !
test started at: 2023 10 17 : 15.55.54
duration: 0d 0h 0m 0s
Highest CommitCharge: 24[MB]	description: Conversion Belgium to RD Coordinets for Belgium municipalities
size indication: number of polygons :300, number of coordinates:876451
result: testresult is OK, duration should also be a few seconds !
test started at: 2023 10 13 : 13.53.21
duration: 0d 0h 0m 1s
Highest CommitCharge: Not (Yet) Measured	description: Conversion Belgium to RD Coordinets for Belgium municipalities
size indication: number of polygons :300, number of coordinates:876451
result: testresult is OK, duration should also be a few seconds !
test started at: 2023 09 01 : 13.29.21
duration: 0d 0h 0m 1s
Highest CommitCharge: Not (Yet) Measured	description: Conversion Belgium to RD Coordinets for Belgium municipalities
size indication: number of polygons :300, number of coordinates:876451
result: testresult is OK, duration should also be a few seconds !
test started at: 2023 08 25 : 11.45.25
duration: 0d 0h 0m 0s
Highest CommitCharge: Not (Yet) Measured
t1630 expandtest C1C2
description: RSLight 2020 expanding test , https://pbl.sliksvn.com/ruimtescanner/PBL/ProjDir/branches/RSLight_2020, revision: 6517
mantis : [issue](http://mantis.objectvision.nl/view.php?id=1429)
result: OK
test started at: 2024 01 04 : 17.15.34
duration: 0d 0h 0m 23s
Highest CommitCharge: Not Measured	description: RSLight 2020 expanding test , https://pbl.sliksvn.com/ruimtescanner/PBL/ProjDir/branches/RSLight_2020, revision: 6517
mantis : [issue](http://mantis.objectvision.nl/view.php?id=1429)
result: OK
test started at: 2023 12 19 : 09.01.35
duration: 0d 0h 0m 25s
Highest CommitCharge: 398[MB]	description: RSLight 2020 expanding test , https://pbl.sliksvn.com/ruimtescanner/PBL/ProjDir/branches/RSLight_2020, revision: 6517
mantis : [issue](http://mantis.objectvision.nl/view.php?id=1429)
result: OK
test started at: 2023 12 05 : 16.39.26
duration: 0d 0h 0m 22s
Highest CommitCharge: 416[MB]	description: RSLight 2020 expanding test , https://pbl.sliksvn.com/ruimtescanner/PBL/ProjDir/branches/RSLight_2020, revision: 6517
mantis : [issue](http://mantis.objectvision.nl/view.php?id=1429)
result: OK
test started at: 2023 11 08 : 17.25.28
duration: 0d 0h 0m 23s
Highest CommitCharge: 420[MB]	description: RSLight 2020 expanding test , https://pbl.sliksvn.com/ruimtescanner/PBL/ProjDir/branches/RSLight_2020, revision: 6517
mantis : [issue](http://mantis.objectvision.nl/view.php?id=1429)
result: OK
test started at: 2023 11 03 : 17.31.47
duration: 0d 0h 0m 23s
Highest CommitCharge: 417[MB]	description: RSLight 2020 expanding test , https://pbl.sliksvn.com/ruimtescanner/PBL/ProjDir/branches/RSLight_2020, revision: 6517
mantis : [issue](http://mantis.objectvision.nl/view.php?id=1429)
result: OK
test started at: 2023 10 20 : 15.18.12
duration: 0d 0h 0m 23s
Highest CommitCharge: 417[MB]				
t1630 expandtest C1S2
description: RSLight 2020 expanding test , https://pbl.sliksvn.com/ruimtescanner/PBL/ProjDir/branches/RSLight_2020, revision: 6517
mantis : [issue](http://mantis.objectvision.nl/view.php?id=1429)
result: OK
test started at: 2024 01 04 : 17.16.00
duration: 0d 0h 0m 20s
Highest CommitCharge: Not Measured	description: RSLight 2020 expanding test , https://pbl.sliksvn.com/ruimtescanner/PBL/ProjDir/branches/RSLight_2020, revision: 6517
mantis : [issue](http://mantis.objectvision.nl/view.php?id=1429)
result: OK
test started at: 2023 12 19 : 09.02.02
duration: 0d 0h 0m 20s
Highest CommitCharge: 350[MB]	description: RSLight 2020 expanding test , https://pbl.sliksvn.com/ruimtescanner/PBL/ProjDir/branches/RSLight_2020, revision: 6517
mantis : [issue](http://mantis.objectvision.nl/view.php?id=1429)
result: OK
test started at: 2023 12 05 : 16.39.52
duration: 0d 0h 0m 21s
Highest CommitCharge: 414[MB]	description: RSLight 2020 expanding test , https://pbl.sliksvn.com/ruimtescanner/PBL/ProjDir/branches/RSLight_2020, revision: 6517
mantis : [issue](http://mantis.objectvision.nl/view.php?id=1429)
result: OK
test started at: 2023 11 08 : 17.25.54
duration: 0d 0h 0m 21s
Highest CommitCharge: 421[MB]	description: RSLight 2020 expanding test , https://pbl.sliksvn.com/ruimtescanner/PBL/ProjDir/branches/RSLight_2020, revision: 6517
mantis : [issue](http://mantis.objectvision.nl/view.php?id=1429)
result: OK
test started at: 2023 11 03 : 17.32.13
duration: 0d 0h 0m 22s
Highest CommitCharge: 418[MB]	description: RSLight 2020 expanding test , https://pbl.sliksvn.com/ruimtescanner/PBL/ProjDir/branches/RSLight_2020, revision: 6517
mantis : [issue](http://mantis.objectvision.nl/view.php?id=1429)
result: OK
test started at: 2023 10 20 : 15.18.38
duration: 0d 0h 0m 22s
Highest CommitCharge: 458[MB]				
t1630 expandtest S1C2
description: RSLight 2020 expanding test , https://pbl.sliksvn.com/ruimtescanner/PBL/ProjDir/branches/RSLight_2020, revision: 6517
mantis : [issue](http://mantis.objectvision.nl/view.php?id=1429)
result: OK
test started at: 2024 01 04 : 17.16.23
duration: 0d 0h 0m 21s
Highest CommitCharge: Not Measured	description: RSLight 2020 expanding test , https://pbl.sliksvn.com/ruimtescanner/PBL/ProjDir/branches/RSLight_2020, revision: 6517
mantis : [issue](http://mantis.objectvision.nl/view.php?id=1429)
result: OK
test started at: 2023 12 19 : 09.02.25
duration: 0d 0h 0m 20s
Highest CommitCharge: 353[MB]	description: RSLight 2020 expanding test , https://pbl.sliksvn.com/ruimtescanner/PBL/ProjDir/branches/RSLight_2020, revision: 6517
mantis : [issue](http://mantis.objectvision.nl/view.php?id=1429)
result: OK
test started at: 2023 12 05 : 16.40.16
duration: 0d 0h 0m 22s
Highest CommitCharge: 415[MB]	description: RSLight 2020 expanding test , https://pbl.sliksvn.com/ruimtescanner/PBL/ProjDir/branches/RSLight_2020, revision: 6517
mantis : [issue](http://mantis.objectvision.nl/view.php?id=1429)
result: OK
test started at: 2023 11 08 : 17.26.18
duration: 0d 0h 0m 22s
Highest CommitCharge: 420[MB]	description: RSLight 2020 expanding test , https://pbl.sliksvn.com/ruimtescanner/PBL/ProjDir/branches/RSLight_2020, revision: 6517
mantis : [issue](http://mantis.objectvision.nl/view.php?id=1429)
result: OK
test started at: 2023 11 03 : 17.32.38
duration: 0d 0h 0m 22s
Highest CommitCharge: 459[MB]	description: RSLight 2020 expanding test , https://pbl.sliksvn.com/ruimtescanner/PBL/ProjDir/branches/RSLight_2020, revision: 6517
mantis : [issue](http://mantis.objectvision.nl/view.php?id=1429)
result: OK
test started at: 2023 10 20 : 15.19.02
duration: 0d 0h 0m 21s
Highest CommitCharge: 418[MB]				
t1630 expandtest S1S2
description: RSLight 2020 expanding test , https://pbl.sliksvn.com/ruimtescanner/PBL/ProjDir/branches/RSLight_2020, revision: 6517
mantis : [issue](http://mantis.objectvision.nl/view.php?id=1429)
result: OK
test started at: 2024 01 04 : 17.16.47
duration: 0d 0h 0m 21s
Highest CommitCharge: Not Measured	description: RSLight 2020 expanding test , https://pbl.sliksvn.com/ruimtescanner/PBL/ProjDir/branches/RSLight_2020, revision: 6517
mantis : [issue](http://mantis.objectvision.nl/view.php?id=1429)
result: OK
test started at: 2023 12 19 : 09.02.48
duration: 0d 0h 0m 20s
Highest CommitCharge: 354[MB]	description: RSLight 2020 expanding test , https://pbl.sliksvn.com/ruimtescanner/PBL/ProjDir/branches/RSLight_2020, revision: 6517
mantis : [issue](http://mantis.objectvision.nl/view.php?id=1429)
result: OK
test started at: 2023 12 05 : 16.40.41
duration: 0d 0h 0m 21s
Highest CommitCharge: 351[MB]	description: RSLight 2020 expanding test , https://pbl.sliksvn.com/ruimtescanner/PBL/ProjDir/branches/RSLight_2020, revision: 6517
mantis : [issue](http://mantis.objectvision.nl/view.php?id=1429)
result: OK
test started at: 2023 11 08 : 17.26.43
duration: 0d 0h 0m 22s
Highest CommitCharge: 420[MB]	description: RSLight 2020 expanding test , https://pbl.sliksvn.com/ruimtescanner/PBL/ProjDir/branches/RSLight_2020, revision: 6517
mantis : [issue](http://mantis.objectvision.nl/view.php?id=1429)
result: OK
test started at: 2023 11 03 : 17.33.02
duration: 0d 0h 0m 22s
Highest CommitCharge: 418[MB]	description: RSLight 2020 expanding test , https://pbl.sliksvn.com/ruimtescanner/PBL/ProjDir/branches/RSLight_2020, revision: 6517
mantis : [issue](http://mantis.objectvision.nl/view.php?id=1429)
result: OK
test started at: 2023 10 20 : 15.19.26
duration: 0d 0h 0m 21s
Highest CommitCharge: 419[MB]				
t1640 value info
description: compare detail page value info on aggregations
result: FALSE, not identical to version 14.5.0
mantis : [issue](http://mantis.objectvision.nl/view.php?id=1434)
test started at: 2024 01 04 : 17.17.11
duration: 0d 0h 0m 6s
Highest CommitCharge: Not Measured	description: compare detail page value info on aggregations
result: FALSE, not identical to version 14.5.0
mantis : [issue](http://mantis.objectvision.nl/view.php?id=1434)
test started at: 2023 12 19 : 09.03.11
duration: 0d 0h 0m 6s
Highest CommitCharge: 57[MB]	description: compare detail page value info on aggregations
result: OK, identical to version 14.5.0
mantis : [issue](http://mantis.objectvision.nl/view.php?id=1434)
test started at: 2023 12 05 : 16.41.05
duration: 0d 0h 0m 6s
Highest CommitCharge: 57[MB]	description: compare detail page value info on aggregations
result: OK, identical to version 14.5.0
mantis : [issue](http://mantis.objectvision.nl/view.php?id=1434)
test started at: 2023 11 08 : 17.27.08
duration: 0d 0h 0m 7s
Highest CommitCharge: 57[MB]	description: compare detail page value info on aggregations
result: OK, identical to version 14.5.0
mantis : [issue](http://mantis.objectvision.nl/view.php?id=1434)
test started at: 2023 11 07 : 11.05.35
duration: 0d 0h 0m 6s
Highest CommitCharge: 56[MB]					
t1642 value info group by
description: compare detail page statistics info on geometry
result: FALSE, not identical to version 14.5.0
mantis : [issue](http://mantis.objectvision.nl/view.php?id=1438)
test started at: 2024 01 04 : 17.17.18
duration: 0d 0h 0m 13s
Highest CommitCharge: Not Measured	description: compare detail page statistics info on geometry
result: FALSE, not identical to version 14.5.0
mantis : [issue](http://mantis.objectvision.nl/view.php?id=1438)
test started at: 2023 12 19 : 09.03.18
duration: 0d 0h 0m 13s
Highest CommitCharge: 53[MB]	description: compare detail page statistics info on geometry
result: OK, identical to version 14.5.0
mantis : [issue](http://mantis.objectvision.nl/view.php?id=1438)
test started at: 2023 12 05 : 16.41.12
duration: 0d 0h 0m 13s
Highest CommitCharge: 54[MB]	description: compare detail page statistics info on geometry
result: OK, identical to version 14.5.0
mantis : [issue](http://mantis.objectvision.nl/view.php?id=1438)
test started at: 2023 11 08 : 17.27.15
duration: 0d 0h 0m 7s
Highest CommitCharge: 53[MB]	description: compare detail page statistics info on geometry
result: OK, identical to version 14.5.0
mantis : [issue](http://mantis.objectvision.nl/view.php?id=1438)
test started at: 2023 11 06 : 17.00.52
duration: 0d 0h 0m 8s
Highest CommitCharge: 51[MB]					
t1742 command statistics