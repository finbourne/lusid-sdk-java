# com.finbourne.lusid.model.ComplianceRunV3Info
A saved V3 compliance run: what it was asked to evaluate, where it is in its lifecycle, and the outcome of each  portfolio whose result has been saved.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**runType** | **String** | Available values: Standard, Test. | [optional] [default to String]
**schedule** | **String** | Available values: PreTrade, PostTrade. | [optional] [default to String]
**portfolioIds** | [**List&lt;ResourceId&gt;**](ResourceId.md) |  | [optional] [default to List<ResourceId>]
**ruleIds** | [**List&lt;ResourceId&gt;**](ResourceId.md) |  | [optional] [default to List<ResourceId>]
**ruleGroupIds** | [**List&lt;ResourceId&gt;**](ResourceId.md) |  | [optional] [default to List<ResourceId>]
**evaluationEffectiveAt** | [**OffsetDateTime**](OffsetDateTime.md) |  | [optional] [default to OffsetDateTime]
**evaluationAsAt** | [**OffsetDateTime**](OffsetDateTime.md) |  | [optional] [default to OffsetDateTime]
**defaultRecipeId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**instigatedAt** | [**OffsetDateTime**](OffsetDateTime.md) |  | [optional] [default to OffsetDateTime]
**instigatedBy** | **String** |  | [optional] [default to String]
**completedAt** | [**OffsetDateTime**](OffsetDateTime.md) |  | [optional] [default to OffsetDateTime]
**status** | **String** | Available values: Pending, Running, Completed, Errored, Incomplete. | [optional] [default to String]
**statusReason** | **String** |  | [optional] [default to String]
**portfolioOutcomes** | [**List&lt;ComplianceRunV3PortfolioOutcome&gt;**](ComplianceRunV3PortfolioOutcome.md) |  | [optional] [default to List<ComplianceRunV3PortfolioOutcome>]

```java
import com.finbourne.lusid.model.ComplianceRunV3Info;
import java.util.*;
import java.lang.System;
import java.net.URI;

ResourceId Id = new ResourceId();
@jakarta.annotation.Nullable String RunType = "example RunType";
@jakarta.annotation.Nullable String Schedule = "example Schedule";
@jakarta.annotation.Nullable List<ResourceId> PortfolioIds = new List<ResourceId>();
@jakarta.annotation.Nullable List<ResourceId> RuleIds = new List<ResourceId>();
@jakarta.annotation.Nullable List<ResourceId> RuleGroupIds = new List<ResourceId>();
OffsetDateTime EvaluationEffectiveAt = OffsetDateTime.now();
OffsetDateTime EvaluationAsAt = OffsetDateTime.now();
ResourceId DefaultRecipeId = new ResourceId();
OffsetDateTime InstigatedAt = OffsetDateTime.now();
@jakarta.annotation.Nullable String InstigatedBy = "example InstigatedBy";
@jakarta.annotation.Nullable OffsetDateTime CompletedAt = OffsetDateTime.now();
@jakarta.annotation.Nullable String Status = "example Status";
@jakarta.annotation.Nullable String StatusReason = "example StatusReason";
@jakarta.annotation.Nullable List<ComplianceRunV3PortfolioOutcome> PortfolioOutcomes = new List<ComplianceRunV3PortfolioOutcome>();


ComplianceRunV3Info complianceRunV3InfoInstance = new ComplianceRunV3Info()
    .Id(Id)
    .RunType(RunType)
    .Schedule(Schedule)
    .PortfolioIds(PortfolioIds)
    .RuleIds(RuleIds)
    .RuleGroupIds(RuleGroupIds)
    .EvaluationEffectiveAt(EvaluationEffectiveAt)
    .EvaluationAsAt(EvaluationAsAt)
    .DefaultRecipeId(DefaultRecipeId)
    .InstigatedAt(InstigatedAt)
    .InstigatedBy(InstigatedBy)
    .CompletedAt(CompletedAt)
    .Status(Status)
    .StatusReason(StatusReason)
    .PortfolioOutcomes(PortfolioOutcomes);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
