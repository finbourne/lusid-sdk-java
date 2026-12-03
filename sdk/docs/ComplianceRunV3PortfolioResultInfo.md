# com.finbourne.lusid.model.ComplianceRunV3PortfolioResultInfo
A saved V3 compliance run's result for one portfolio: the portfolio's outcome and the result of each rule  evaluated. It carries the run's type, schedule and evaluation datetimes so results can be searched without the run.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**runId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**portfolioId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**runType** | **String** | Available values: Standard, Test. | [optional] [default to String]
**schedule** | **String** | Available values: PreTrade, PostTrade. | [optional] [default to String]
**evaluationEffectiveAt** | [**OffsetDateTime**](OffsetDateTime.md) |  | [optional] [default to OffsetDateTime]
**evaluationAsAt** | [**OffsetDateTime**](OffsetDateTime.md) |  | [optional] [default to OffsetDateTime]
**instigatedAt** | [**OffsetDateTime**](OffsetDateTime.md) |  | [optional] [default to OffsetDateTime]
**outcome** | **String** | Available values: Success, Warning, Failure, MissingData, Errored. | [optional] [default to String]
**errorReason** | **String** |  | [optional] [default to String]
**ruleResults** | [**List&lt;ComplianceRunV3PortfolioRuleResult&gt;**](ComplianceRunV3PortfolioRuleResult.md) |  | [optional] [default to List<ComplianceRunV3PortfolioRuleResult>]

```java
import com.finbourne.lusid.model.ComplianceRunV3PortfolioResultInfo;
import java.util.*;
import java.lang.System;
import java.net.URI;

ResourceId Id = new ResourceId();
ResourceId RunId = new ResourceId();
ResourceId PortfolioId = new ResourceId();
@jakarta.annotation.Nullable String RunType = "example RunType";
@jakarta.annotation.Nullable String Schedule = "example Schedule";
OffsetDateTime EvaluationEffectiveAt = OffsetDateTime.now();
OffsetDateTime EvaluationAsAt = OffsetDateTime.now();
OffsetDateTime InstigatedAt = OffsetDateTime.now();
@jakarta.annotation.Nullable String Outcome = "example Outcome";
@jakarta.annotation.Nullable String ErrorReason = "example ErrorReason";
@jakarta.annotation.Nullable List<ComplianceRunV3PortfolioRuleResult> RuleResults = new List<ComplianceRunV3PortfolioRuleResult>();


ComplianceRunV3PortfolioResultInfo complianceRunV3PortfolioResultInfoInstance = new ComplianceRunV3PortfolioResultInfo()
    .Id(Id)
    .RunId(RunId)
    .PortfolioId(PortfolioId)
    .RunType(RunType)
    .Schedule(Schedule)
    .EvaluationEffectiveAt(EvaluationEffectiveAt)
    .EvaluationAsAt(EvaluationAsAt)
    .InstigatedAt(InstigatedAt)
    .Outcome(Outcome)
    .ErrorReason(ErrorReason)
    .RuleResults(RuleResults);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
