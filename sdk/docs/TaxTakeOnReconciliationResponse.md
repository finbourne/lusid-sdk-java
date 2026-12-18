# com.finbourne.lusid.model.TaxTakeOnReconciliationResponse
The reconciliation of a chargeable gains take-on: what LUSID holds against the take-on as loaded, one row for each check.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**fundId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**effectiveAt** | [**OffsetDateTime**](OffsetDateTime.md) | The take-on date the reconciliation was read at. | [optional] [default to OffsetDateTime]
**asAt** | [**OffsetDateTime**](OffsetDateTime.md) | The asAt the reconciliation was read at. | [optional] [default to OffsetDateTime]
**isCompany** | **Boolean** | True when the Fund is a company, so the checks cover each of its member funds within the return. | [optional] [default to Boolean]
**summary** | [**TaxTakeOnCheckSummary**](TaxTakeOnCheckSummary.md) |  | [optional] [default to TaxTakeOnCheckSummary]
**checks** | [**List&lt;TaxTakeOnCheckRow&gt;**](TaxTakeOnCheckRow.md) | The checks, one row for each item compared. | [optional] [default to List<TaxTakeOnCheckRow>]

```java
import com.finbourne.lusid.model.TaxTakeOnReconciliationResponse;
import java.util.*;
import java.lang.System;
import java.net.URI;

ResourceId FundId = new ResourceId();
OffsetDateTime EffectiveAt = OffsetDateTime.now();
OffsetDateTime AsAt = OffsetDateTime.now();
Boolean IsCompany = true;
TaxTakeOnCheckSummary Summary = new TaxTakeOnCheckSummary();
@jakarta.annotation.Nullable List<TaxTakeOnCheckRow> Checks = new List<TaxTakeOnCheckRow>();


TaxTakeOnReconciliationResponse taxTakeOnReconciliationResponseInstance = new TaxTakeOnReconciliationResponse()
    .FundId(FundId)
    .EffectiveAt(EffectiveAt)
    .AsAt(AsAt)
    .IsCompany(IsCompany)
    .Summary(Summary)
    .Checks(Checks);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
