# com.finbourne.lusid.model.StringMapPair

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**sourceValue** | **String** | The value to map from. Must be unique within the list (case-sensitive). May be an empty string. | [default to String]
**targetValue** | **String** | The value the sourceValue maps to. May be an empty string. | [default to String]

```java
import com.finbourne.lusid.model.StringMapPair;
import java.util.*;
import java.lang.System;
import java.net.URI;

String SourceValue = "example SourceValue";
String TargetValue = "example TargetValue";


StringMapPair stringMapPairInstance = new StringMapPair()
    .SourceValue(SourceValue)
    .TargetValue(TargetValue);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
