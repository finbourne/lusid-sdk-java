# com.finbourne.lusid.model.StringMapList

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**values** | [**List&lt;StringMapPair&gt;**](StringMapPair.md) | The source-to-target string mappings in the list, returned in the order they were upserted. Each sourceValue must be unique (case-sensitive). | [default to List<StringMapPair>]

```java
import com.finbourne.lusid.model.StringMapList;
import java.util.*;
import java.lang.System;
import java.net.URI;

List<StringMapPair> Values = new List<StringMapPair>();


StringMapList stringMapListInstance = new StringMapList()
    .Values(Values);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
