# Full test process

# what is tested
For each release a full test is performed, checking:
- if the results of projects are still the same/comparable
- the performance of projects
- the highest committed RAM memory charged

A setup can already be made available on the [[releases]] page before the test results are ready, but then as pre-lease.   
After the tests results are checked and published, the version may become the (latest) release. 

# current tests

Test|administrator|source
:-- | :-- | :-- 
T010 Operator test (multiple MT variants)|Martin|https://github.com/ObjectVision/GeoDMS-Test
T050 Storage Write Shape Polygon Folder Compare|Martin|https://github.com/ObjectVision/GeoDMS-Test
T060 Storage BAGSnapshot Utrecht GeoPackage Compare|Martin|https://github.com/ObjectVision/GeoDMS-Test
T100 network connect|Martin|https://github.com/ObjectVision/GeoDMS-Test
T102 network od pc6 sparse|Martin|https://github.com/ObjectVision/GeoDMS-Test
T151 conversie bl rd test|Martin|https://github.com/ObjectVision/GeoDMS-Test
T1630 expandtests (multiple MT variants)|Martin|https://github.com/ObjectVision/GeoDMS-Test
T1640 value info|Martin|https://github.com/ObjectVision/GeoDMS-Test
t1642 value info group by|Martin|https://github.com/ObjectVision/GeoDMS-Test
t1742 command statistics|Martin|https://github.com/ObjectVision/GeoDMS-Test
t200 grid Poly2Grid|Martin|https://github.com/ObjectVision/GeoDMS-Test
t300 xml ReadParse|Martin|https://github.com/ObjectVision/GeoDMS-Test
t301 BAG ResidentialType|Martin|https://github.com/ObjectVision/GeoDMS-Test
t405 1 NetworkModel PBL prepare data
t405 2 NetworkModel PBL indicator results test
t410 NetworkModel EU indicator results test
t510 vesta indicator results test
t520 sawec tellingen results test
t611 lus demo 2023 results test
t640 1 RSopen prepare base data
t640 2 RSopen MakeVariantData
t640 3 RSopen indicator results test
t710 2UP indicator results zonder CalCache
t711 2UP indicator results met CalCache
t810 ValLuisa Czech LU POP
t910 cusa2 Africa test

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

