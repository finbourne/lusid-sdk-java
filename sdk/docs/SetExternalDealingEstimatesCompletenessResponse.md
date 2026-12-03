# com.finbourne.lusid.model.SetExternalDealingEstimatesCompletenessResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**fundId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**dealingPoint** | [**OffsetDateTime**](OffsetDateTime.md) | The dealing point the declaration is for: the exact date and time of the valuation point that reads the estimates. It can be declared before that valuation point exists. | [optional] [default to OffsetDateTime]
**complete** | **Boolean** | Whether the external dealing estimates at the dealing point are complete. False reopens a point that was complete. | [optional] [default to Boolean]
**sourceSystem** | **String** | The one sending system whose set is declared, as if it had sent its set with that completeness. Leave it out to declare the whole dealing point, whatever systems loaded it: every share class is then complete, or not, and one with no estimates is complete with no flow. | [optional] [default to String]
**shareClassCompleteness** | **Map&lt;String, Boolean&gt;** | Whether the external dealing estimates of each share class of the fund are complete at the dealing point once the declaration is applied, keyed by the share class&#39;s LUSID instrument id. | [optional] [default to Map<String, Boolean>]
**links** | [**List&lt;Link&gt;**](Link.md) |  | [optional] [default to List<Link>]

```java
import com.finbourne.lusid.model.SetExternalDealingEstimatesCompletenessResponse;
import java.util.*;
import java.lang.System;
import java.net.URI;

ResourceId FundId = new ResourceId();
OffsetDateTime DealingPoint = OffsetDateTime.now();
Boolean Complete = true;
@jakarta.annotation.Nullable String SourceSystem = "example SourceSystem";
@jakarta.annotation.Nullable Map<String, Boolean> ShareClassCompleteness = new Map<String, Boolean>();
@jakarta.annotation.Nullable List<Link> Links = new List<Link>();


SetExternalDealingEstimatesCompletenessResponse setExternalDealingEstimatesCompletenessResponseInstance = new SetExternalDealingEstimatesCompletenessResponse()
    .FundId(FundId)
    .DealingPoint(DealingPoint)
    .Complete(Complete)
    .SourceSystem(SourceSystem)
    .ShareClassCompleteness(ShareClassCompleteness)
    .Links(Links);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
