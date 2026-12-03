# com.finbourne.lusid.model.AllocationEventReverseRequest
The request used to reverse a booked Allocation Event: why, and when the mirror postings are dated.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**reason** | **String** | Why the booked event is being reversed. | [default to String]
**effectiveAt** | [**OffsetDateTime**](OffsetDateTime.md) | The date to post the mirror entries at. Defaults to the original event date unless that period is closed, when it defaults to the current date. | [optional] [default to OffsetDateTime]
**backdated** | **Boolean** | Whether to post the mirror entries at the original event date even when that period is closed. Defaults to false. | [optional] [default to Boolean]
**receiptReference** | **String** | The reference, or posting id, of a cure receipt on the event to reverse instead of the event: the defaulter&#39;s receipt against its defaulted receivable. Its cash becomes a refund payable to the defaulter and the Default&#39;s defaulted receivable and overcall are restored. Refused while a refund payment the cure gave rise to stands. | [optional] [default to String]
**refundPaymentReference** | **String** | The reference of a refund payment on the event to reverse instead of the event: the refund becomes payable again and its cash comes back into the books. | [optional] [default to String]

```java
import com.finbourne.lusid.model.AllocationEventReverseRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

String Reason = "example Reason";
@jakarta.annotation.Nullable OffsetDateTime EffectiveAt = OffsetDateTime.now();
Boolean Backdated = true;
@jakarta.annotation.Nullable String ReceiptReference = "example ReceiptReference";
@jakarta.annotation.Nullable String RefundPaymentReference = "example RefundPaymentReference";


AllocationEventReverseRequest allocationEventReverseRequestInstance = new AllocationEventReverseRequest()
    .Reason(Reason)
    .EffectiveAt(EffectiveAt)
    .Backdated(Backdated)
    .ReceiptReference(ReceiptReference)
    .RefundPaymentReference(RefundPaymentReference);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
