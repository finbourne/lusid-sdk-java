# com.finbourne.lusid.model.NavTypeHoldingsRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**navTypeCode** | **String** | The code of the NAV type whose holdings are set. When not provided the primary NAV type is used. | [optional] [default to String]
**holdings** | [**List&lt;AdjustHoldingRequest&gt;**](AdjustHoldingRequest.md) | The complete set of target holdings for the NAV type&#39;s derived portfolio. | [default to List<AdjustHoldingRequest>]
**reconciliationMethods** | **List&lt;String&gt;** | Optional parameter for specifying a reconciliation method: e.g. FxForward. Available values: FxForward. | [optional] [default to List<String>]
**overrideMovementName** | **String** | Optional parameter to override movement name for the set holdings. | [optional] [default to String]
**overrideOffsetMovementName** | **String** | Optional parameter to create an additional offset movement for the set holdings with this new name and transaction type: CarryAsPnl. | [optional] [default to String]

```java
import com.finbourne.lusid.model.NavTypeHoldingsRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

@jakarta.annotation.Nullable String NavTypeCode = "example NavTypeCode";
List<AdjustHoldingRequest> Holdings = new List<AdjustHoldingRequest>();
@jakarta.annotation.Nullable List<String> ReconciliationMethods = new List<String>();
@jakarta.annotation.Nullable String OverrideMovementName = "example OverrideMovementName";
@jakarta.annotation.Nullable String OverrideOffsetMovementName = "example OverrideOffsetMovementName";


NavTypeHoldingsRequest navTypeHoldingsRequestInstance = new NavTypeHoldingsRequest()
    .NavTypeCode(NavTypeCode)
    .Holdings(Holdings)
    .ReconciliationMethods(ReconciliationMethods)
    .OverrideMovementName(OverrideMovementName)
    .OverrideOffsetMovementName(OverrideOffsetMovementName);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
