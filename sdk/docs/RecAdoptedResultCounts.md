# com.finbourne.lusid.model.RecAdoptedResultCounts
Counts for the results of earlier instances that a result set currently adopts.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**total** | **Integer** | The number of results this result set currently adopts. | [default to Integer]
**byReviewStatus** | [**RecResultCountByReviewStatus**](RecResultCountByReviewStatus.md) |  | [default to RecResultCountByReviewStatus]
**openExceptions** | [**RecOpenExceptionCounts**](RecOpenExceptionCounts.md) |  | [default to RecOpenExceptionCounts]
**closedExceptions** | [**RecClosedExceptionCounts**](RecClosedExceptionCounts.md) |  | [default to RecClosedExceptionCounts]

```java
import com.finbourne.lusid.model.RecAdoptedResultCounts;
import java.util.*;
import java.lang.System;
import java.net.URI;

Integer Total = new Integer("100.00");
RecResultCountByReviewStatus ByReviewStatus = new RecResultCountByReviewStatus();
RecOpenExceptionCounts OpenExceptions = new RecOpenExceptionCounts();
RecClosedExceptionCounts ClosedExceptions = new RecClosedExceptionCounts();


RecAdoptedResultCounts recAdoptedResultCountsInstance = new RecAdoptedResultCounts()
    .Total(Total)
    .ByReviewStatus(ByReviewStatus)
    .OpenExceptions(OpenExceptions)
    .ClosedExceptions(ClosedExceptions);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
