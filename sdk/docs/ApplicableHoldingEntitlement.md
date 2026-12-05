# com.finbourne.lusid.model.ApplicableHoldingEntitlement
What a holding entitlement booked in a portfolio, or why it booked nothing.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**holdingEntitlementId** | **String** |  | [default to String]
**portfolioId** | [**ResourceId**](ResourceId.md) |  | [default to ResourceId]
**holdingEntitlementPortfolioId** | [**ResourceId**](ResourceId.md) |  | [default to ResourceId]
**holdingId** | **Long** |  | [default to Long]
**instrumentScope** | **String** |  | [default to String]
**lusidInstrumentId** | **String** |  | [default to String]
**exDate** | [**OffsetDateTime**](OffsetDateTime.md) |  | [default to OffsetDateTime]
**status** | **String** |  | [default to String]
**transactions** | [**List&lt;Transaction&gt;**](Transaction.md) |  | [optional] [default to List<Transaction>]
**diagnostics** | [**List&lt;TransactionDiagnostics&gt;**](TransactionDiagnostics.md) |  | [optional] [default to List<TransactionDiagnostics>]

```java
import com.finbourne.lusid.model.ApplicableHoldingEntitlement;
import java.util.*;
import java.lang.System;
import java.net.URI;

String HoldingEntitlementId = "example HoldingEntitlementId";
ResourceId PortfolioId = new ResourceId();
ResourceId HoldingEntitlementPortfolioId = new ResourceId();
Long HoldingId = new Long("100.00");
String InstrumentScope = "example InstrumentScope";
String LusidInstrumentId = "example LusidInstrumentId";
OffsetDateTime ExDate = OffsetDateTime.now();
String Status = "example Status";
@jakarta.annotation.Nullable List<Transaction> Transactions = new List<Transaction>();
@jakarta.annotation.Nullable List<TransactionDiagnostics> Diagnostics = new List<TransactionDiagnostics>();


ApplicableHoldingEntitlement applicableHoldingEntitlementInstance = new ApplicableHoldingEntitlement()
    .HoldingEntitlementId(HoldingEntitlementId)
    .PortfolioId(PortfolioId)
    .HoldingEntitlementPortfolioId(HoldingEntitlementPortfolioId)
    .HoldingId(HoldingId)
    .InstrumentScope(InstrumentScope)
    .LusidInstrumentId(LusidInstrumentId)
    .ExDate(ExDate)
    .Status(Status)
    .Transactions(Transactions)
    .Diagnostics(Diagnostics);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
