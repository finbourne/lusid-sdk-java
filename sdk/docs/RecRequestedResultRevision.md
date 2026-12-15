# com.finbourne.lusid.model.RecRequestedResultRevision
A result flagged for re-review as part of a Request Revisions decision.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**recResultId** | **String** | The id of the result to flag for re-review, as carried on the result itself, e.g. &#39;Holding-break-3&#39;. Resolved within the run this result set is for, or within instanceId when it is given. | [default to String]
**commentText** | **String** | An optional per-result comment added to the result&#39;s user comments. | [optional] [default to String]
**instanceId** | [**RecInstanceId**](RecInstanceId.md) |  | [optional] [default to RecInstanceId]

```java
import com.finbourne.lusid.model.RecRequestedResultRevision;
import java.util.*;
import java.lang.System;
import java.net.URI;

String RecResultId = "example RecResultId";
@jakarta.annotation.Nullable String CommentText = "example CommentText";
RecInstanceId InstanceId = new RecInstanceId();


RecRequestedResultRevision recRequestedResultRevisionInstance = new RecRequestedResultRevision()
    .RecResultId(RecResultId)
    .CommentText(CommentText)
    .InstanceId(InstanceId);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
