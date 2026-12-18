# com.finbourne.lusid.model.AllocationEventBatchReceiptRequest
The request used to record cash received from several investors against one booked capital call.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**receipts** | [**List&lt;AllocationEventReceiptRequest&gt;**](AllocationEventReceiptRequest.md) | The receipts to record, between 1 and 500. Each carries a reference, and each is from a different investor record. | [default to List<AllocationEventReceiptRequest>]

```java
import com.finbourne.lusid.model.AllocationEventBatchReceiptRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

List<AllocationEventReceiptRequest> Receipts = new List<AllocationEventReceiptRequest>();


AllocationEventBatchReceiptRequest allocationEventBatchReceiptRequestInstance = new AllocationEventBatchReceiptRequest()
    .Receipts(Receipts);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
