# com.finbourne.lusid.model.ComplianceV3ResolvedPortfolioRule
A V3 compliance rule that applies to a portfolio, and how it came to apply.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**rule** | [**ComplianceRuleV3Response**](ComplianceRuleV3Response.md) |  | [optional] [default to ComplianceRuleV3Response]
**source** | **String** | Available values: Direct. | [optional] [default to String]

```java
import com.finbourne.lusid.model.ComplianceV3ResolvedPortfolioRule;
import java.util.*;
import java.lang.System;
import java.net.URI;

ComplianceRuleV3Response Rule = new ComplianceRuleV3Response();
@jakarta.annotation.Nullable String Source = "example Source";


ComplianceV3ResolvedPortfolioRule complianceV3ResolvedPortfolioRuleInstance = new ComplianceV3ResolvedPortfolioRule()
    .Rule(Rule)
    .Source(Source);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
