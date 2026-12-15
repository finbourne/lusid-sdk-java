# com.finbourne.lusid.model.PortfolioHoldingEntitlementRequest
A holding entitlement to create or update, with the portfolio it belongs to.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**portfolioId** | [**ResourceId**](ResourceId.md) |  | [default to ResourceId]
**holdingEntitlement** | [**HoldingEntitlementRequest**](HoldingEntitlementRequest.md) |  | [default to HoldingEntitlementRequest]

```java
import com.finbourne.lusid.model.PortfolioHoldingEntitlementRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

ResourceId PortfolioId = new ResourceId();
HoldingEntitlementRequest HoldingEntitlement = new HoldingEntitlementRequest();


PortfolioHoldingEntitlementRequest portfolioHoldingEntitlementRequestInstance = new PortfolioHoldingEntitlementRequest()
    .PortfolioId(PortfolioId)
    .HoldingEntitlement(HoldingEntitlement);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
