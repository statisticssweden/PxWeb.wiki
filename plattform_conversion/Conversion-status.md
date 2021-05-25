Status can be: **In Progress**, **Converted**, **Tested**, **Done** or **Removed**.

| DLL                             | Organisation | Responsible        | Status     | Comments                 |
| ------------------------------- | ------------ | ------------------ | ---------- | ------------------------ |
|PCAxis.Core.dll | SCB  |Bragdén|Converted| |
|PCAxis.Common.dll | SCB  |Klinton|Converted| |
PxMenu.dll | SCB |Nordberg|Converted | |
PCAxis.PX.Core.dll | SCB |Klinton|Converted| |
PCAxis.PxExtend.dll | SCB |Klinton| Converted| |
PCAxis.Query.dll | SCB |Klinton|Converted| |
PXWeb.SavedQuery.MsSql.dll | SCB |Klinton|Converted|There were no references in NetStandard so I added the nuget package to the PXWeb project|
PXWeb.SavedQuery.Oracle.dll | SCB |Klinton|Converted|There were no references in NetStandard so I added the nuget package to the PXWeb project|
MsSqlDatamodelMenu.dll | SCB |Klinton|Converted| |
~~OleDbDatamodelMenu.dll~~| SCB | Klinton|Removed| |
OracleDatamodelMenu.dll | SCB |Klinton|Converted| |
PX.Serializers.Json.dll | SCB |Mossbäck|Converted| |
PCAxis.Html5Table.dll | SCB |Klinton|Converted| |
PCAxis.Sdmx.dll | SCB |Mossbäck|Converted| |
JsonStat2Serializer.dll | SSB | TeamDos |Converted| |
PCAxis.Serializers.JsonStat.dll | SSB | TeamDos |Converted| |
PCAxis.Excel.dll | SCB |Klinton|Converted| |
PCAxis.Encryption.dll | SCB |Klinton|Converted| |
PCAxis.Metadata.dll | SCB |Klinton|Converted| |
~~PCAxis.Sql.Exceptions.dll~~ | SSB | | | Now included in the PCAxis.Sql-Nuget|  
~~PCAxis.Sql.DbConfig.dll~~ | SSB | | | Now included in the PCAxis.Sql-Nuget |
ConfigDatamodelMenu.dll | SCB |Mossbäck|Converted| |
PCAxis.Sql.dll | SSB | TeamDos | Converted | Working, but does not include Latvian fix yet |
~~PCAxis.Search.dll~~ | SCB |||Will not be converted until Lucene.net has a nuget (not beta version) targeting .net Standard |
~~PX.Database.dll~~ | SCB | |Removed | |