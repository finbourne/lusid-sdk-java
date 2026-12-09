# com.finbourne.lusid.model.SetComplianceV3PortfolioAssignmentRequest
The V3 compliance rules to attach to a portfolio, replacing those attached to it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ruleIds** | [**List&lt;ResourceId&gt;**](ResourceId.md) |  | [default to List<ResourceId>]

```java
import com.finbourne.lusid.model.SetComplianceV3PortfolioAssignmentRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

List<ResourceId> RuleIds = new List<ResourceId>();


SetComplianceV3PortfolioAssignmentRequest setComplianceV3PortfolioAssignmentRequestInstance = new SetComplianceV3PortfolioAssignmentRequest()
    .RuleIds(RuleIds);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
