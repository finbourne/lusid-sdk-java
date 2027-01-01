# com.finbourne.lusid.model.TaxTakeOnSignOffDetails
The sign-off of a chargeable gains take-on: who signed it off, when, and the reconciliation they signed.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**signedOffBy** | **String** | The identifier of the user who signed the take-on off. | [optional] [default to String]
**signedOffAt** | [**OffsetDateTime**](OffsetDateTime.md) | The datetime the take-on was signed off. | [optional] [default to OffsetDateTime]
**takeOnDate** | [**OffsetDateTime**](OffsetDateTime.md) | The take-on date that was signed off. While the sign-off is in force, no set holdings, adjust holdings or cancellation of either dated on or before it is accepted on a locked portfolio. | [optional] [default to OffsetDateTime]
**reconciliationAsAt** | [**OffsetDateTime**](OffsetDateTime.md) | The asAt of the reconciliation that was signed off. | [optional] [default to OffsetDateTime]
**summary** | [**TaxTakeOnCheckSummary**](TaxTakeOnCheckSummary.md) |  | [optional] [default to TaxTakeOnCheckSummary]
**lockedFunds** | [**List&lt;ResourceId&gt;**](ResourceId.md) | The scope and code of each fund whose portfolios the sign-off locks: the fund itself and, for a company, each member fund within its return. Every portfolio of each fund is locked, the fund&#39;s own portfolios as well as those its tax figures are read from. | [optional] [default to List<ResourceId>]

```java
import com.finbourne.lusid.model.TaxTakeOnSignOffDetails;
import java.util.*;
import java.lang.System;
import java.net.URI;

@jakarta.annotation.Nullable String SignedOffBy = "example SignedOffBy";
OffsetDateTime SignedOffAt = OffsetDateTime.now();
OffsetDateTime TakeOnDate = OffsetDateTime.now();
OffsetDateTime ReconciliationAsAt = OffsetDateTime.now();
TaxTakeOnCheckSummary Summary = new TaxTakeOnCheckSummary();
@jakarta.annotation.Nullable List<ResourceId> LockedFunds = new List<ResourceId>();


TaxTakeOnSignOffDetails taxTakeOnSignOffDetailsInstance = new TaxTakeOnSignOffDetails()
    .SignedOffBy(SignedOffBy)
    .SignedOffAt(SignedOffAt)
    .TakeOnDate(TakeOnDate)
    .ReconciliationAsAt(ReconciliationAsAt)
    .Summary(Summary)
    .LockedFunds(LockedFunds);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
