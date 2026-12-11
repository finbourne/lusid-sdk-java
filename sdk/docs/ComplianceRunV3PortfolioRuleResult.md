# com.finbourne.lusid.model.ComplianceRunV3PortfolioRuleResult
One rule's result within a saved portfolio result.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ruleId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**errorReason** | **String** |  | [optional] [default to String]
**successfulGroupCount** | **Integer** |  | [optional] [default to Integer]
**description** | **String** |  | [optional] [default to String]
**groupResults** | [**List&lt;ComplianceRunV3PortfolioGroupResult&gt;**](ComplianceRunV3PortfolioGroupResult.md) |  | [optional] [default to List<ComplianceRunV3PortfolioGroupResult>]
**attachedDirectly** | **Boolean** |  | [optional] [default to Boolean]

```java
import com.finbourne.lusid.model.ComplianceRunV3PortfolioRuleResult;
import java.util.*;
import java.lang.System;
import java.net.URI;

ResourceId RuleId = new ResourceId();
@jakarta.annotation.Nullable String ErrorReason = "example ErrorReason";
Integer SuccessfulGroupCount = new Integer("100.00");
@jakarta.annotation.Nullable String Description = "example Description";
@jakarta.annotation.Nullable List<ComplianceRunV3PortfolioGroupResult> GroupResults = new List<ComplianceRunV3PortfolioGroupResult>();
Boolean AttachedDirectly = true;


ComplianceRunV3PortfolioRuleResult complianceRunV3PortfolioRuleResultInstance = new ComplianceRunV3PortfolioRuleResult()
    .RuleId(RuleId)
    .ErrorReason(ErrorReason)
    .SuccessfulGroupCount(SuccessfulGroupCount)
    .Description(Description)
    .GroupResults(GroupResults)
    .AttachedDirectly(AttachedDirectly);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
