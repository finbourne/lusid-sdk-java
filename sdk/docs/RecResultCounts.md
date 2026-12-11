# com.finbourne.lusid.model.RecResultCounts
Counts of results broken down by the structural categories that align with the review configuration.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**total** | **Integer** | The total number of results in this result set, across all categories. | [default to Integer]
**openExceptions** | [**RecOpenExceptionCounts**](RecOpenExceptionCounts.md) |  | [default to RecOpenExceptionCounts]
**closedExceptions** | [**RecClosedExceptionCounts**](RecClosedExceptionCounts.md) |  | [default to RecClosedExceptionCounts]
**matches** | [**RecMatchCounts**](RecMatchCounts.md) |  | [default to RecMatchCounts]
**adopted** | [**RecAdoptedResultCounts**](RecAdoptedResultCounts.md) |  | [default to RecAdoptedResultCounts]

```java
import com.finbourne.lusid.model.RecResultCounts;
import java.util.*;
import java.lang.System;
import java.net.URI;

Integer Total = new Integer("100.00");
RecOpenExceptionCounts OpenExceptions = new RecOpenExceptionCounts();
RecClosedExceptionCounts ClosedExceptions = new RecClosedExceptionCounts();
RecMatchCounts Matches = new RecMatchCounts();
RecAdoptedResultCounts Adopted = new RecAdoptedResultCounts();


RecResultCounts recResultCountsInstance = new RecResultCounts()
    .Total(Total)
    .OpenExceptions(OpenExceptions)
    .ClosedExceptions(ClosedExceptions)
    .Matches(Matches)
    .Adopted(Adopted);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
