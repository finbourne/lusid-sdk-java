# com.finbourne.lusid.model.PartnerAllocationTableDryRunResult
The dry run of a partner allocation table: the table as the dry run left it, the period's allocation with the  table's rows applied, and what became of each bucket the table holds. Nothing is booked.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**table** | [**PartnerAllocationTable**](PartnerAllocationTable.md) |  | [default to PartnerAllocationTable]
**run** | [**PartnerAllocationRunResult**](PartnerAllocationRunResult.md) |  | [default to PartnerAllocationRunResult]
**buckets** | [**List&lt;PartnerAllocationTableBucketOutcome&gt;**](PartnerAllocationTableBucketOutcome.md) | What became of each bucket the table holds. | [default to List<PartnerAllocationTableBucketOutcome>]

```java
import com.finbourne.lusid.model.PartnerAllocationTableDryRunResult;
import java.util.*;
import java.lang.System;
import java.net.URI;

PartnerAllocationTable Table = new PartnerAllocationTable();
PartnerAllocationRunResult Run = new PartnerAllocationRunResult();
List<PartnerAllocationTableBucketOutcome> Buckets = new List<PartnerAllocationTableBucketOutcome>();


PartnerAllocationTableDryRunResult partnerAllocationTableDryRunResultInstance = new PartnerAllocationTableDryRunResult()
    .Table(Table)
    .Run(Run)
    .Buckets(Buckets);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
