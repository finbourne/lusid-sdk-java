# com.finbourne.lusid.model.ComplianceRunV3PortfolioOutcome
The outcome of a saved compliance run's result for one portfolio.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**portfolioId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**outcome** | **String** | Available values: Success, Warning, Failure, MissingData, Errored. | [optional] [default to String]

```java
import com.finbourne.lusid.model.ComplianceRunV3PortfolioOutcome;
import java.util.*;
import java.lang.System;
import java.net.URI;

ResourceId PortfolioId = new ResourceId();
@jakarta.annotation.Nullable String Outcome = "example Outcome";


ComplianceRunV3PortfolioOutcome complianceRunV3PortfolioOutcomeInstance = new ComplianceRunV3PortfolioOutcome()
    .PortfolioId(PortfolioId)
    .Outcome(Outcome);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
