# com.finbourne.lusid.model.ComplianceRunV3PortfolioGroupResult
One group of a rule that did not succeed within a saved portfolio result.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**groupKey** | **String** |  | [optional] [default to String]
**outcome** | **String** | Available values: Success, Warning, Failure, MissingData, Errored. | [optional] [default to String]
**description** | **String** |  | [optional] [default to String]
**orderIds** | [**List&lt;ResourceId&gt;**](ResourceId.md) |  | [optional] [default to List<ResourceId>]
**missingData** | [**List&lt;ComplianceRunV3MissingDataItem&gt;**](ComplianceRunV3MissingDataItem.md) |  | [optional] [default to List<ComplianceRunV3MissingDataItem>]
**missingDataCount** | **Integer** |  | [optional] [default to Integer]
**breachedLimitLevels** | **List&lt;String&gt;** |  | [optional] [default to List<String>]

```java
import com.finbourne.lusid.model.ComplianceRunV3PortfolioGroupResult;
import java.util.*;
import java.lang.System;
import java.net.URI;

@jakarta.annotation.Nullable String GroupKey = "example GroupKey";
@jakarta.annotation.Nullable String Outcome = "example Outcome";
@jakarta.annotation.Nullable String Description = "example Description";
@jakarta.annotation.Nullable List<ResourceId> OrderIds = new List<ResourceId>();
@jakarta.annotation.Nullable List<ComplianceRunV3MissingDataItem> MissingData = new List<ComplianceRunV3MissingDataItem>();
Integer MissingDataCount = new Integer("100.00");
@jakarta.annotation.Nullable List<String> BreachedLimitLevels = new List<String>();


ComplianceRunV3PortfolioGroupResult complianceRunV3PortfolioGroupResultInstance = new ComplianceRunV3PortfolioGroupResult()
    .GroupKey(GroupKey)
    .Outcome(Outcome)
    .Description(Description)
    .OrderIds(OrderIds)
    .MissingData(MissingData)
    .MissingDataCount(MissingDataCount)
    .BreachedLimitLevels(BreachedLimitLevels);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
