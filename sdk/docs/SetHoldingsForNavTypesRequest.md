# com.finbourne.lusid.model.SetHoldingsForNavTypesRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**navTypes** | [**List&lt;NavTypeHoldingsRequest&gt;**](NavTypeHoldingsRequest.md) | The holdings to set, one entry per NAV type. Each entry names its NAV type and contains the target holdings and optional reconciliation and movement overrides for it. A NAV type may appear only once. | [default to List<NavTypeHoldingsRequest>]

```java
import com.finbourne.lusid.model.SetHoldingsForNavTypesRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

List<NavTypeHoldingsRequest> NavTypes = new List<NavTypeHoldingsRequest>();


SetHoldingsForNavTypesRequest setHoldingsForNavTypesRequestInstance = new SetHoldingsForNavTypesRequest()
    .NavTypes(NavTypes);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
