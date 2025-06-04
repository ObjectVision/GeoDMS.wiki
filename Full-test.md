# Introduction
Geodms release candidates go through multiple stages of testing where the full test is the final stage. The full test consists of a series of regression tests that range from small operator tests to larger project tests.

# How the testing works
Regression testing is performed using the following profiler: https://github.com/ObjectVision/GeoDMS/tree/v17/profiler, written in python. This profiler samples a user defined process every second until the process ends. Key variables for each sample are: cpu-usage, commit charge, number of threads, total-read and total-write.

The entrypoint of testing a new geodms release candidate is full.py which can be found [here](https://github.com/ObjectVision/GeoDMS-Test/tree/main/batch). Parameterization of full.py is similar to the previously used full.bat: full.py -version [version] -MT1 [S1 or C1] -MT2 [S2 or C2] -MT3 [S3 or C3]. Testing version 17.4.6 under S1 S2 and S3 is invoked through:
```shell
full.py -version 17.4.6 -MT1 S1 -MT2 S2 -MT3 S3
``` 
Invoking the above command runs all defined tests for version 17.4.6 under multithreading settings S1 S2 S3. At the end of the testingprocess a final report is produced. The profiler gathers the results of the version currently tested plus results of all geodms versions with semantic version number smaller or equal to the currently tested version. A final report looks as follows:
![image](https://github.com/user-attachments/assets/4a51d355-c162-4269-bfd6-9abaad565755)

Each test ends with one of three states: "OK":green, "TIMEOUT":grey or "Failed":red. Success of a test is determined depending on the test by the return code of the invoked runtime, binary file comparison, geodms test calculation rule or TIMEOUT. The TIMEOUT is default being hit when a test runs more than one hour.

Rows denote a given test, columns denote a given combination of geodms version and multithreading settings. Each row-col test element gives the status at first but can be expanded by clicking on the arrow-dropdown for more details. The whole row can be expanded by clicking on the test name. Each row-col test element has three tools: the file-tool shows the log of the given test. The globe-tool copies the used geodmsrun command to clipboard and the line-tool opens a figure with full profiles of the current test and all tests to the right of that row-col test element. The figure for t401_1_NetworkModel_PBL_prepare_data looks for instance as follows:
![image](https://github.com/user-attachments/assets/a8328fb0-f0d2-43b8-9ada-d72f78a8eaa3)


# Process
A setup can already be made available on the [Releases](https://github.com/ObjectVision/GeoDMS/releases) page before the test results are ready, but then as pre-lease.   
After the tests results are checked and published, the version may become the (latest) release. 

# Test naming convention
Tests are named as follows: t[number]_[optional:major]_[optional:minor]_[name]. Examples of valid test names are: t010_operator_test, t405_1_NetworkModel_PBL_prepare_data and T405_2_1_NetworkModel_PBL_zonderFence.

# Current tests
name|owner|repo|item|success
:-- | :-- | :-- | :-- | :-- 
t010_operator_test (multiple MT variants)|Martin|[link](https://github.com/ObjectVision/GeoDMS-Test)||
t050_Storage_Write_Shape_Polygon_Folder_Compare|Martin|[link](https://github.com/ObjectVision/GeoDMS-Test)||
t060_Storage_BAGSnapshot_Utrecht_GeoPackage_Compare|Martin|[link](https://github.com/ObjectVision/GeoDMS-Test)||
t100_network_connect|Martin|[link](https://github.com/ObjectVision/GeoDMS-Test)||
t101_network_od_pc4_dense|Martin|[link](https://github.com/ObjectVision/GeoDMS-Test)||
t102_network_od_pc6_sparse|Martin|[link](https://github.com/ObjectVision/GeoDMS-Test)||
t151_conversie_bl_rd_test|Martin|[link](https://github.com/ObjectVision/GeoDMS-Test)||
t200_grid_Poly2Grid|Martin|[link](https://github.com/ObjectVision/GeoDMS-Test)||
t300_xml_ReadParse|Martin|[link](https://github.com/ObjectVision/GeoDMS-Test)||
t301_BAG_ResidentialType|Martin|[link](https://github.com/ObjectVision/GeoDMS-Test)||
t405_1_NetworkModel PBL_prepare_data|Jip|[link](https://github.com/ObjectVision/NetworkModel_PBL/tree/RegressieTest)||
t405_2_1_NetworkModel_PBL_zonder_fence|Jip|[link](https://github.com/ObjectVision/NetworkModel_PBL/tree/RegressieTest)||
t405_2_2_NetworkModel_PBL_indicator_zonder_fence|Jip|[link](https://github.com/ObjectVision/NetworkModel_PBL/tree/RegressieTest)||
t405_3_1_NetworkModel_PBL_met_fence|Jip|[link](https://github.com/ObjectVision/NetworkModel_PBL/tree/RegressieTest)||
t405_3_2_NetworkModel_PBL_indicator_met_fence|Jip|[link](https://github.com/ObjectVision/NetworkModel_PBL/tree/RegressieTest)||
t410_NetworkModel_EU_indicator_results_test|Jip|[link](https://github.com/ObjectVision/NetworkModel_EU/tree/RegressieTest)||
t611_lus_demo_2023_results_test|Jip|[link](http://svn.objectvision.nl/public/geodms/prj/lus_demo)||
t641_1_1_RSopen_prepare_base_data_Generate_Run1|Jip|[link](https://github.com/ObjectVision/RSopen/tree/Regressietest_wLB)||
t641_1_2_RSopen_prepare_base_data|Jip|[link](https://github.com/ObjectVision/RSopen/tree/Regressietest_wLB)||
t641_2_RSopen_MakeVariantData_Generate_Run1|Jip|[link](https://github.com/ObjectVision/RSopen/tree/Regressietest_wLB)||
t641_2_RSopen_MakeVariantData|Jip|[link](https://github.com/ObjectVision/RSopen/tree/Regressietest_wLB)||
t641_3_RSopen_indicator_results_test_Generate|Jip|[link](https://github.com/ObjectVision/RSopen/tree/Regressietest_wLB)||
t641_3_RSopen_indicator_results_test_result_html|Jip|[link](https://github.com/ObjectVision/RSopen/tree/Regressietest_wLB)||
t710_2UP_indicator_results_zonder_CalCache|Erik|||
t711_2UP_indicator_results_met_CalCache|Erik|||
t720_2BURP|Jip|[link](https://github.com/ObjectVision/2BURP/tree/RegressionTest)||
t810_ValLuisa_Czech_LU_POP|Erik|[link](https://github.com/ObjectVision/valuisa)||
t910_cusa2_Africa_test|Jip|[link](https://github.com/ObjectVision/cusa2_Africa)||
t1630_expandtests_(multiple MT variants)|Martin|[link](https://github.com/ObjectVision/GeoDMS-Test)||
t1640_value_info|Martin|[link](https://github.com/ObjectVision/GeoDMS-Test)||
t1642_value_info_group_by|Martin|[link](https://github.com/ObjectVision/GeoDMS-Test)||
t1742_command_statistics|Martin|[link](https://github.com/ObjectVision/GeoDMS-Test)||

old:
t530 Hestia Zeewolde in 3 PG's||git repo: https://github.com/RuudvandenWijngaart/VestaDV<br>branch: GeoDmsFullTest_Hestia2024<br>file: Runs/hestiarun.dms<br>item: /t530_hestia2024/result_html<br>ConfigOption: %HestiaDataDir%=E:\sourceData\SD51<br>SourceData from https://pbl.sliksvn.com/vesta/SD51||
t640 1 RSopen prepare base data|Jip|774b78d4, git repo: https://github.com/ObjectVision/RSopen; ||
t640 2 RSopen MakeVariantData|Jip|774b78d4, git repo: https://github.com/ObjectVision/RSopen;||
t640 3 RSopen indicator results test|Jip|774b78d4, git repo: https://github.com/ObjectVision/RSopen;||

gui:

