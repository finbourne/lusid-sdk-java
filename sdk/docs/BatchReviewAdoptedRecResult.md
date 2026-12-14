# com.finbourne.lusid.model.BatchReviewAdoptedRecResult
A result of an earlier instance that the batch item's instance has adopted, named by its id in its home instance.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**recResultId** | **String** | The result&#39;s id within its home instance, e.g. &#39;Holding-break-3&#39;. | [default to String]
**instanceId** | [**RecInstanceId**](RecInstanceId.md) |  | [default to RecInstanceId]

```java
import com.finbourne.lusid.model.BatchReviewAdoptedRecResult;
import java.util.*;
import java.lang.System;
import java.net.URI;

String RecResultId = "example RecResultId";
RecInstanceId InstanceId = new RecInstanceId();


BatchReviewAdoptedRecResult batchReviewAdoptedRecResultInstance = new BatchReviewAdoptedRecResult()
    .RecResultId(RecResultId)
    .InstanceId(InstanceId);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
