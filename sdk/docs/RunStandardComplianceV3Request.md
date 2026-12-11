# com.finbourne.lusid.model.RunStandardComplianceV3Request
A request for a Standard run: each of the given portfolios evaluated on its own against the V3 compliance rules  attached to it, valuing holdings with the supplied recipe, and each portfolio's result saved. A PreTrade run also  includes each portfolio's live order flow.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**portfolioIds** | [**List&lt;ResourceId&gt;**](ResourceId.md) |  | [default to List<ResourceId>]
**recipeId** | [**ResourceId**](ResourceId.md) |  | [default to ResourceId]
**evaluationEffectiveAt** | [**OffsetDateTime**](OffsetDateTime.md) |  | [optional] [default to OffsetDateTime]
**evaluationAsAt** | [**OffsetDateTime**](OffsetDateTime.md) |  | [optional] [default to OffsetDateTime]
**schedule** | **String** | Available values: PreTrade, PostTrade. | [default to String]
**runScope** | **String** |  | [optional] [default to String]

```java
import com.finbourne.lusid.model.RunStandardComplianceV3Request;
import java.util.*;
import java.lang.System;
import java.net.URI;

List<ResourceId> PortfolioIds = new List<ResourceId>();
ResourceId RecipeId = new ResourceId();
@jakarta.annotation.Nullable OffsetDateTime EvaluationEffectiveAt = OffsetDateTime.now();
@jakarta.annotation.Nullable OffsetDateTime EvaluationAsAt = OffsetDateTime.now();
String Schedule = "example Schedule";
@jakarta.annotation.Nullable String RunScope = "example RunScope";


RunStandardComplianceV3Request runStandardComplianceV3RequestInstance = new RunStandardComplianceV3Request()
    .PortfolioIds(PortfolioIds)
    .RecipeId(RecipeId)
    .EvaluationEffectiveAt(EvaluationEffectiveAt)
    .EvaluationAsAt(EvaluationAsAt)
    .Schedule(Schedule)
    .RunScope(RunScope);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
