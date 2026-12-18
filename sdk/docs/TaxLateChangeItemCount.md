# com.finbourne.lusid.model.TaxLateChangeItemCount

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**level** | **String** | The level of the tax records. Available values: ReturnLine, Provision, PoolRecord, Holding, DisposalMatch, Classification. | [default to String]
**added** | **Integer** | The number of items at this level known only as the records stand. | [default to Integer]
**removed** | **Integer** | The number of items at this level known only when the return was finalised. | [default to Integer]
**changed** | **Integer** | The number of items at this level whose figures differ. | [default to Integer]

```java
import com.finbourne.lusid.model.TaxLateChangeItemCount;
import java.util.*;
import java.lang.System;
import java.net.URI;

String Level = "example Level";
Integer Added = new Integer("100.00");
Integer Removed = new Integer("100.00");
Integer Changed = new Integer("100.00");


TaxLateChangeItemCount taxLateChangeItemCountInstance = new TaxLateChangeItemCount()
    .Level(Level)
    .Added(Added)
    .Removed(Removed)
    .Changed(Changed);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
