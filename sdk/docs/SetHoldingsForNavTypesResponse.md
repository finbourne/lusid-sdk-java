# com.finbourne.lusid.model.SetHoldingsForNavTypesResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**successes** | [**Map&lt;String, AdjustHolding&gt;**](AdjustHolding.md) | The NAV types for which holdings were successfully set, keyed by NAV type code. | [optional] [default to Map<String, AdjustHolding>]
**failed** | [**Map&lt;String, ErrorDetail&gt;**](ErrorDetail.md) | The NAV types for which set holdings failed, keyed by NAV type code, with the reason for each failure. | [optional] [default to Map<String, ErrorDetail>]
**links** | [**List&lt;Link&gt;**](Link.md) |  | [optional] [default to List<Link>]

```java
import com.finbourne.lusid.model.SetHoldingsForNavTypesResponse;
import java.util.*;
import java.lang.System;
import java.net.URI;

@jakarta.annotation.Nullable Map<String, AdjustHolding> Successes = new Map<String, AdjustHolding>();
@jakarta.annotation.Nullable Map<String, ErrorDetail> Failed = new Map<String, ErrorDetail>();
@jakarta.annotation.Nullable List<Link> Links = new List<Link>();


SetHoldingsForNavTypesResponse setHoldingsForNavTypesResponseInstance = new SetHoldingsForNavTypesResponse()
    .Successes(Successes)
    .Failed(Failed)
    .Links(Links);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
