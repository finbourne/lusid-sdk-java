# com.finbourne.lusid.model.TaxTakeOnSignOffRequest
A request to sign off a chargeable gains take-on: the take-on date and the asAt of the reconciliation that was read.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**effectiveAt** | [**OffsetDateTime**](OffsetDateTime.md) | The take-on date to sign off. | [default to OffsetDateTime]
**asAt** | [**OffsetDateTime**](OffsetDateTime.md) | The asAt of the reconciliation that was read and is being signed off, as returned by GetTaxTakeOnReconciliation. | [default to OffsetDateTime]

```java
import com.finbourne.lusid.model.TaxTakeOnSignOffRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

OffsetDateTime EffectiveAt = OffsetDateTime.now();
OffsetDateTime AsAt = OffsetDateTime.now();


TaxTakeOnSignOffRequest taxTakeOnSignOffRequestInstance = new TaxTakeOnSignOffRequest()
    .EffectiveAt(EffectiveAt)
    .AsAt(AsAt);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
