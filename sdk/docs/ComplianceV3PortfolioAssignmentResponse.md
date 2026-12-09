# com.finbourne.lusid.model.ComplianceV3PortfolioAssignmentResponse
The V3 compliance rules attached to a portfolio.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**portfolioId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**ruleIds** | [**List&lt;ResourceId&gt;**](ResourceId.md) |  | [optional] [default to List<ResourceId>]
**asAt** | [**OffsetDateTime**](OffsetDateTime.md) |  | [optional] [default to OffsetDateTime]

```java
import com.finbourne.lusid.model.ComplianceV3PortfolioAssignmentResponse;
import java.util.*;
import java.lang.System;
import java.net.URI;

ResourceId PortfolioId = new ResourceId();
@jakarta.annotation.Nullable List<ResourceId> RuleIds = new List<ResourceId>();
OffsetDateTime AsAt = OffsetDateTime.now();


ComplianceV3PortfolioAssignmentResponse complianceV3PortfolioAssignmentResponseInstance = new ComplianceV3PortfolioAssignmentResponse()
    .PortfolioId(PortfolioId)
    .RuleIds(RuleIds)
    .AsAt(AsAt);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
