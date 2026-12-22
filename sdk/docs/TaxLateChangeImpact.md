# com.finbourne.lusid.model.TaxLateChangeImpact

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**taxPeriod** | [**TaxAccountingPeriod**](TaxAccountingPeriod.md) |  | [default to TaxAccountingPeriod]
**returnStatus** | **String** | The status of the period&#39;s tax return at asAt. A return has late changes only once it is Final. Available values: Draft, Prepared, Reviewed, SignedOff, Final. | [default to String]
**finalAsAt** | [**OffsetDateTime**](OffsetDateTime.md) | The asAt the return went Final, which the tax records are compared from. Absent when the return is not Final, in which case nothing is compared. | [optional] [default to OffsetDateTime]
**asAt** | [**OffsetDateTime**](OffsetDateTime.md) | The asAt the tax records as they stand were read at. | [default to OffsetDateTime]
**hasLateChanges** | **Boolean** | Whether any item of the tax records changed, or any transaction or instrument event that can reach them was written, since the return went Final. | [default to Boolean]
**impactDigest** | **String** | Identifies the late changes found: two reads that find the same changed items and the same late transactions give the same digest, whatever asAt each was made at. Absent when the return is not Final. | [optional] [default to String]
**acknowledged** | **Boolean** | Whether the late changes this digest identifies have been acknowledged: true when the latest acknowledgement recorded by asAt is of this digest. It goes back to false when the period&#39;s records change again. | [default to Boolean]
**figures** | [**List&lt;TaxLateChangeFigure&gt;**](TaxLateChangeFigure.md) | The headline figures of the return as it was finalised and as it stands. Empty when the return is not Final. | [default to List<TaxLateChangeFigure>]
**changedItemCounts** | [**List&lt;TaxLateChangeItemCount&gt;**](TaxLateChangeItemCount.md) | The number of changed items at each level of the tax records. Empty when the return is not Final. | [default to List<TaxLateChangeItemCount>]
**provisionsCompared** | **Boolean** | Whether the provisions are among the items compared. False where the provisions of more than 12 valuation points would have to be computed again, in which case the other levels are still compared. | [default to Boolean]
**lateTransactions** | [**List&lt;TaxLateTransaction&gt;**](TaxLateTransaction.md) | The transactions of the Fund&#39;s own portfolios, dated on or before the end of the tax period, that were added, amended or cancelled since the return went Final, ordered by portfolio and transaction id. At most 500 are listed. | [default to List<TaxLateTransaction>]
**lateTransactionCount** | **Integer** | The number of late transactions, however many are listed. | [default to Integer]
**instrumentEvents** | [**List&lt;TaxChangeCause&gt;**](TaxChangeCause.md) | The instrument events on instruments the Fund holds or has traded that were created, amended or cancelled since the return went Final. | [default to List<TaxChangeCause>]
**corrections** | [**TaxLateChangeCorrections**](TaxLateChangeCorrections.md) |  | [default to TaxLateChangeCorrections]
**acknowledgements** | [**List&lt;TaxLateChangeAcknowledgement&gt;**](TaxLateChangeAcknowledgement.md) | The acknowledgements recorded against the return&#39;s late changes by asAt, oldest first. Each is of the late changes as they stood when it was made, which its impactDigest identifies. | [default to List<TaxLateChangeAcknowledgement>]

```java
import com.finbourne.lusid.model.TaxLateChangeImpact;
import java.util.*;
import java.lang.System;
import java.net.URI;

TaxAccountingPeriod TaxPeriod = new TaxAccountingPeriod();
String ReturnStatus = "example ReturnStatus";
@jakarta.annotation.Nullable OffsetDateTime FinalAsAt = OffsetDateTime.now();
OffsetDateTime AsAt = OffsetDateTime.now();
Boolean HasLateChanges = true;
@jakarta.annotation.Nullable String ImpactDigest = "example ImpactDigest";
Boolean Acknowledged = true;
List<TaxLateChangeFigure> Figures = new List<TaxLateChangeFigure>();
List<TaxLateChangeItemCount> ChangedItemCounts = new List<TaxLateChangeItemCount>();
Boolean ProvisionsCompared = true;
List<TaxLateTransaction> LateTransactions = new List<TaxLateTransaction>();
Integer LateTransactionCount = new Integer("100.00");
List<TaxChangeCause> InstrumentEvents = new List<TaxChangeCause>();
TaxLateChangeCorrections Corrections = new TaxLateChangeCorrections();
List<TaxLateChangeAcknowledgement> Acknowledgements = new List<TaxLateChangeAcknowledgement>();


TaxLateChangeImpact taxLateChangeImpactInstance = new TaxLateChangeImpact()
    .TaxPeriod(TaxPeriod)
    .ReturnStatus(ReturnStatus)
    .FinalAsAt(FinalAsAt)
    .AsAt(AsAt)
    .HasLateChanges(HasLateChanges)
    .ImpactDigest(ImpactDigest)
    .Acknowledged(Acknowledged)
    .Figures(Figures)
    .ChangedItemCounts(ChangedItemCounts)
    .ProvisionsCompared(ProvisionsCompared)
    .LateTransactions(LateTransactions)
    .LateTransactionCount(LateTransactionCount)
    .InstrumentEvents(InstrumentEvents)
    .Corrections(Corrections)
    .Acknowledgements(Acknowledgements);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
