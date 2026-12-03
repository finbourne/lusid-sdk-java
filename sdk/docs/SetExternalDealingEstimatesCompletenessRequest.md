# com.finbourne.lusid.model.SetExternalDealingEstimatesCompletenessRequest
A declaration that the external dealing estimates of the fund named in the route are complete, or not, at a dealing point, made without resending any of them.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**dealingPoint** | [**OffsetDateTime**](OffsetDateTime.md) |  | [default to OffsetDateTime]
**complete** | **Boolean** |  | [default to Boolean]
**sourceSystem** | **String** |  | [optional] [default to String]
**reason** | **String** |  | [optional] [default to String]

```java
import com.finbourne.lusid.model.SetExternalDealingEstimatesCompletenessRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

OffsetDateTime DealingPoint = OffsetDateTime.now();
Boolean Complete = true;
@jakarta.annotation.Nullable String SourceSystem = "example SourceSystem";
@jakarta.annotation.Nullable String Reason = "example Reason";


SetExternalDealingEstimatesCompletenessRequest setExternalDealingEstimatesCompletenessRequestInstance = new SetExternalDealingEstimatesCompletenessRequest()
    .DealingPoint(DealingPoint)
    .Complete(Complete)
    .SourceSystem(SourceSystem)
    .Reason(Reason);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
