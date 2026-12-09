# com.finbourne.lusid.model.ComplianceV3ResolvedPortfolioRulesResponse
The V3 compliance rules that apply to a portfolio, each with its definition and how it came to apply.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**portfolioId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**asAt** | [**OffsetDateTime**](OffsetDateTime.md) |  | [optional] [default to OffsetDateTime]
**rules** | [**List&lt;ComplianceV3ResolvedPortfolioRule&gt;**](ComplianceV3ResolvedPortfolioRule.md) |  | [optional] [default to List<ComplianceV3ResolvedPortfolioRule>]

```java
import com.finbourne.lusid.model.ComplianceV3ResolvedPortfolioRulesResponse;
import java.util.*;
import java.lang.System;
import java.net.URI;

ResourceId PortfolioId = new ResourceId();
OffsetDateTime AsAt = OffsetDateTime.now();
@jakarta.annotation.Nullable List<ComplianceV3ResolvedPortfolioRule> Rules = new List<ComplianceV3ResolvedPortfolioRule>();


ComplianceV3ResolvedPortfolioRulesResponse complianceV3ResolvedPortfolioRulesResponseInstance = new ComplianceV3ResolvedPortfolioRulesResponse()
    .PortfolioId(PortfolioId)
    .AsAt(AsAt)
    .Rules(Rules);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
