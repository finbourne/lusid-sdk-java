# com.finbourne.lusid.model.SplitRateRounding

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**precision** | **Integer** |  | [default to Integer]
**roundingType** | **String** | Available values: None, Down, Up, Nearest. | [default to String]

```java
import com.finbourne.lusid.model.SplitRateRounding;
import java.util.*;
import java.lang.System;
import java.net.URI;

Integer Precision = new Integer("100.00");
String RoundingType = "example RoundingType";


SplitRateRounding splitRateRoundingInstance = new SplitRateRounding()
    .Precision(Precision)
    .RoundingType(RoundingType);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
