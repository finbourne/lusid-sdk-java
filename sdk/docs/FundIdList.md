# com.finbourne.lusid.model.FundIdList

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**values** | [**List&lt;ResourceId&gt;**](ResourceId.md) |  | [default to List<ResourceId>]
**navTypeCodesHint** | **List&lt;String&gt;** | The NAV type codes this list nominates, in priority order; entries may contain &#39;*&#39; wildcards.  For each entry that names no NAV type of its own, the first matching code the fund defines is  picked. An empty hint picks the fund&#39;s primary (official) NAV type; when nothing matches,  NavTypeFallback decides. Optional. | [optional] [default to List<String>]
**entryNavTypeCodes** | **List&lt;String&gt;** | The NAV type code each entry of Values runs on, by position, so the same fund can appear more than  once with different NAV types. An empty string leaves that entry to NavTypeCodesHint. Each other  code must be one the fund defines. Optional; when given it must have one element per entry of Values. | [optional] [default to List<String>]
**navTypeFallback** | **String** | Available values: Primary, Exclude. | [optional] [default to String]

```java
import com.finbourne.lusid.model.FundIdList;
import java.util.*;
import java.lang.System;
import java.net.URI;

List<ResourceId> Values = new List<ResourceId>();
@jakarta.annotation.Nullable List<String> NavTypeCodesHint = new List<String>();
@jakarta.annotation.Nullable List<String> EntryNavTypeCodes = new List<String>();
String NavTypeFallback = "example NavTypeFallback";


FundIdList fundIdListInstance = new FundIdList()
    .Values(Values)
    .NavTypeCodesHint(NavTypeCodesHint)
    .EntryNavTypeCodes(EntryNavTypeCodes)
    .NavTypeFallback(NavTypeFallback);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
