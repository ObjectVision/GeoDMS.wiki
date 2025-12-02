A new storage format developed by us, it is a successor of the [fss] storage. It is a mapped memory storage, which means it is faster than any other storage we use. Additionally, it contains information about the value type of the stored attributes and can also include the attributes automatically in your configuration when reading. Another benefit over fss is that it contains one or two files per attribute, instead of a file for each tile (which could lead to many thousands of files for larger datasets).

You write an MMD using a unit as you would a shapefile, for example. And similarly, you read it as well.



```
unit<uint64> Export_mmd := Result
,	StorageName = "=fileNamePrefix+'tt'+fileNameSuffix +'.mmd'"
{
	attribute<string>                                   OrgName                     := Result/OrgName;
	attribute<string>                                   DestName                    := Result/DestName;
	attribute<s>                                        Traveltime                  := Result/Traveltime;
	attribute<ct>                                       Price                       := Result/Price;
	attribute<ct>                                       Price_augm                  := Result/Price_augm;
	attribute<string>                                   ModeUsed                    := Result/ModeUsed;
	attribute<dam>                                      TravelDist_Bus              := Result/TravelDist_Bus;
	attribute<dam>                                      Traveldist_Metro            := Result/Traveldist_Metro;
	attribute<dam>                                      Traveldist_Tram             := Result/Traveldist_Tram;
	attribute<dam>                                      Traveldist_Rail             := Result/Traveldist_Rail;
	attribute<dam>                                      Traveldist_Ferry            := Result/Traveldist_Ferry;
	attribute<s>                                        W_time                      := Result/W_time, Descr = "Waiting at home";
	attribute<s>                                        V_time                      := Result/V_time;
	attribute<s>                                        PT_time                     := Result/PT_time;
	attribute<s>                                        N_time                      := Result/N_time;
}
```

```
unit<uint64> Read_mmd
: StorageName = "=fileNamePrefix+'tt'+fileNameSuffix +'.mmd'"
, StorageReadOnly = "true"
{

}
```

## since
The format was available as early as 2024, but its initial problems have been resolved in version 18.1.2.
