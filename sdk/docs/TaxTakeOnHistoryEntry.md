# com.finbourne.lusid.model.TaxTakeOnHistoryEntry
One entry in the history of a chargeable gains take-on: a sign-off, a reopening, or a sign-off withdrawn as it was made.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**action** | **String** | SignOff, Reopen, Void for a sign-off that was withdrawn as it was made because the take-on records changed underneath it, or LockWithoutSignOff. A LockWithoutSignOff entry is always the last one and is not a recorded step: it reports that portfolios are locked while no sign-off is in force, as a sign-off or a reopening that failed part way leaves them. Sign the take-on off again to complete it, or reopen it to release them. | [optional] [default to String]
**by** | **String** | The identifier of the user who took the action. Absent on a LockWithoutSignOff entry. | [optional] [default to String]
**at** | [**OffsetDateTime**](OffsetDateTime.md) | The datetime the action was taken. On a LockWithoutSignOff entry, the asAt the status was read at. | [optional] [default to OffsetDateTime]
**takeOnDate** | [**OffsetDateTime**](OffsetDateTime.md) | The take-on date the action applied to. On a LockWithoutSignOff entry, the date the portfolios are locked up to. | [optional] [default to OffsetDateTime]
**reconciliationAsAt** | [**OffsetDateTime**](OffsetDateTime.md) | The asAt of the reconciliation that was signed off. Absent on a reopening. | [optional] [default to OffsetDateTime]
**reason** | **String** | The reason given for a reopening. On a LockWithoutSignOff entry, the portfolios that are locked and what to do. Absent on a sign-off. | [optional] [default to String]
**summary** | [**TaxTakeOnCheckSummary**](TaxTakeOnCheckSummary.md) |  | [optional] [default to TaxTakeOnCheckSummary]

```java
import com.finbourne.lusid.model.TaxTakeOnHistoryEntry;
import java.util.*;
import java.lang.System;
import java.net.URI;

@jakarta.annotation.Nullable String Action = "example Action";
@jakarta.annotation.Nullable String By = "example By";
OffsetDateTime At = OffsetDateTime.now();
OffsetDateTime TakeOnDate = OffsetDateTime.now();
@jakarta.annotation.Nullable OffsetDateTime ReconciliationAsAt = OffsetDateTime.now();
@jakarta.annotation.Nullable String Reason = "example Reason";
TaxTakeOnCheckSummary Summary = new TaxTakeOnCheckSummary();


TaxTakeOnHistoryEntry taxTakeOnHistoryEntryInstance = new TaxTakeOnHistoryEntry()
    .Action(Action)
    .By(By)
    .At(At)
    .TakeOnDate(TakeOnDate)
    .ReconciliationAsAt(ReconciliationAsAt)
    .Reason(Reason)
    .Summary(Summary);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
