# com.finbourne.lusid.model.ComplianceRulePortfolioResult
A rule's result for one portfolio it was assigned to.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**portfolio** | [**ComplianceRuleResultPortfolioDetail**](ComplianceRuleResultPortfolioDetail.md) |  | [default to ComplianceRuleResultPortfolioDetail]
**status** | **String** |  | [default to String]
**groupCounts** | [**ComplianceBreakdownGroupCounts**](ComplianceBreakdownGroupCounts.md) |  | [default to ComplianceBreakdownGroupCounts]
**groupIds** | **List&lt;Integer&gt;** |  | [default to List<Integer>]

```java
import com.finbourne.lusid.model.ComplianceRulePortfolioResult;
import java.util.*;
import java.lang.System;
import java.net.URI;

ComplianceRuleResultPortfolioDetail Portfolio = new ComplianceRuleResultPortfolioDetail();
String Status = "example Status";
ComplianceBreakdownGroupCounts GroupCounts = new ComplianceBreakdownGroupCounts();
List<Integer> GroupIds = new List<Integer>();


ComplianceRulePortfolioResult complianceRulePortfolioResultInstance = new ComplianceRulePortfolioResult()
    .Portfolio(Portfolio)
    .Status(Status)
    .GroupCounts(GroupCounts)
    .GroupIds(GroupIds);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
