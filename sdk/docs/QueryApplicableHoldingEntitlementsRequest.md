# com.finbourne.lusid.model.QueryApplicableHoldingEntitlementsRequest
The window of ex dates to report on the holding entitlements of a portfolio, and the optional timeline to build them under.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**windowStart** | [**OffsetDateTime**](OffsetDateTime.md) | The start of the window of ex dates. Entitlements with an ex date before it are not reported. | [default to OffsetDateTime]
**windowEnd** | [**OffsetDateTime**](OffsetDateTime.md) | The end of the window of ex dates. Entitlements with an ex date after it are not reported. Must not be before the start of the window. | [default to OffsetDateTime]
**recipeId** | [**ResourceId**](ResourceId.md) |  | [default to ResourceId]
**timelineScope** | **String** | The scope of the timeline to be used when building the holding entitlements. | [optional] [default to String]
**timelineCode** | **String** | The code of the timeline to be used when building the holding entitlements. This can optionally include a colon, followed by the Closed Period Id to use at the head of the timeline, for a timeline with unconfirmed periods. | [optional] [default to String]
**closedPeriodId** | **String** | The id of the closed period, on the given timeline, to be used when building the holding entitlements. | [optional] [default to String]

```java
import com.finbourne.lusid.model.QueryApplicableHoldingEntitlementsRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

OffsetDateTime WindowStart = OffsetDateTime.now();
OffsetDateTime WindowEnd = OffsetDateTime.now();
ResourceId RecipeId = new ResourceId();
@jakarta.annotation.Nullable String TimelineScope = "example TimelineScope";
@jakarta.annotation.Nullable String TimelineCode = "example TimelineCode";
@jakarta.annotation.Nullable String ClosedPeriodId = "example ClosedPeriodId";


QueryApplicableHoldingEntitlementsRequest queryApplicableHoldingEntitlementsRequestInstance = new QueryApplicableHoldingEntitlementsRequest()
    .WindowStart(WindowStart)
    .WindowEnd(WindowEnd)
    .RecipeId(RecipeId)
    .TimelineScope(TimelineScope)
    .TimelineCode(TimelineCode)
    .ClosedPeriodId(ClosedPeriodId);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
