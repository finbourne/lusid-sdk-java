# com.finbourne.lusid.model.ManagementFeeResult
The outcome of a management fee calculation.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**fundId** | [**ResourceId**](ResourceId.md) |  | [default to ResourceId]
**periodStart** | [**OffsetDateTime**](OffsetDateTime.md) | The start of the fee period, exclusive. | [default to OffsetDateTime]
**periodEnd** | [**OffsetDateTime**](OffsetDateTime.md) | The end of the fee period, inclusive. | [default to OffsetDateTime]
**basis** | **String** | The capital base the fee is charged on. Available values: Auto, CommittedCapital, InvestedCapital. Auto charges on committed capital until the investment period ends and on invested capital after. | [default to String]
**lines** | [**List&lt;ManagementFeeLine&gt;**](ManagementFeeLine.md) | The fee per partner. | [default to List<ManagementFeeLine>]
**totals** | [**ManagementFeeTotals**](ManagementFeeTotals.md) |  | [optional] [default to ManagementFeeTotals]
**bookedTransactionIds** | **List&lt;String&gt;** | The identifiers of the transactions booked, if any. | [default to List<String>]
**fundTransactionIds** | **List&lt;String&gt;** | The identifiers of the fee transactions the run holds in the fund&#39;s own books, one per partner and fee component, when the run was booked. | [optional] [default to List<String>]
**warnings** | **List&lt;String&gt;** | What booking the run noticed but did not refuse, each starting with its code, for example a payment to the manager on the fee payable in a currency other than the fee&#39;s, which settles none of the payable an offset is set against (FeePaymentCurrencyIgnored), or a prepaid period in the year to the run&#39;s period end whose split between the fee payable and the receivable from the manager is out of date, because a payment to the manager was booked, amended or cancelled since it was derived (FeePrepaidSplitStale): its balances are provisional until the period is re-split. Absent when there is nothing to warn of. | [optional] [default to List<String>]
**totalsByCurrency** | [**List&lt;ManagementFeeCurrencyTotals&gt;**](ManagementFeeCurrencyTotals.md) | The totals per currency the partners are charged the fee in, on every run, whether they are charged in one currency or several. | [optional] [default to List<ManagementFeeCurrencyTotals>]

```java
import com.finbourne.lusid.model.ManagementFeeResult;
import java.util.*;
import java.lang.System;
import java.net.URI;

ResourceId FundId = new ResourceId();
OffsetDateTime PeriodStart = OffsetDateTime.now();
OffsetDateTime PeriodEnd = OffsetDateTime.now();
String Basis = "example Basis";
List<ManagementFeeLine> Lines = new List<ManagementFeeLine>();
ManagementFeeTotals Totals = new ManagementFeeTotals();
List<String> BookedTransactionIds = new List<String>();
@jakarta.annotation.Nullable List<String> FundTransactionIds = new List<String>();
@jakarta.annotation.Nullable List<String> Warnings = new List<String>();
@jakarta.annotation.Nullable List<ManagementFeeCurrencyTotals> TotalsByCurrency = new List<ManagementFeeCurrencyTotals>();


ManagementFeeResult managementFeeResultInstance = new ManagementFeeResult()
    .FundId(FundId)
    .PeriodStart(PeriodStart)
    .PeriodEnd(PeriodEnd)
    .Basis(Basis)
    .Lines(Lines)
    .Totals(Totals)
    .BookedTransactionIds(BookedTransactionIds)
    .FundTransactionIds(FundTransactionIds)
    .Warnings(Warnings)
    .TotalsByCurrency(TotalsByCurrency);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
