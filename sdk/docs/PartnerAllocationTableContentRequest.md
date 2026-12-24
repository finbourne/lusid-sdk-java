# com.finbourne.lusid.model.PartnerAllocationTableContentRequest
The request to replace the content of a partner allocation table: its declarations of completeness and its rows.  The table keeps its fund and its period.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**complete** | **Boolean** | Whether the rows are the whole of the period&#39;s allocation in every bucket, so nothing is left to share. Defaults to false. | [optional] [default to Boolean]
**completeBuckets** | **List&lt;String&gt;** | The buckets the rows are the whole of the period&#39;s allocation in, where the table is not complete as a whole. | [optional] [default to List<String>]
**rows** | [**List&lt;PartnerAllocationTableRow&gt;**](PartnerAllocationTableRow.md) | The amounts supplied, in the order they were supplied. | [default to List<PartnerAllocationTableRow>]

```java
import com.finbourne.lusid.model.PartnerAllocationTableContentRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

Boolean Complete = true;
@jakarta.annotation.Nullable List<String> CompleteBuckets = new List<String>();
List<PartnerAllocationTableRow> Rows = new List<PartnerAllocationTableRow>();


PartnerAllocationTableContentRequest partnerAllocationTableContentRequestInstance = new PartnerAllocationTableContentRequest()
    .Complete(Complete)
    .CompleteBuckets(CompleteBuckets)
    .Rows(Rows);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
