# com.finbourne.lusid.model.PartnerAllocationTableBucketOutcome
What became of one bucket a partner allocation table holds in a dry run.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**bucket** | **String** | The allocation bucket. | [default to String]
**poolAmount** | **java.math.BigDecimal** | The period&#39;s amount in the bucket, signed as the partners&#39; capital moves. | [default to java.math.BigDecimal]
**supplied** | **java.math.BigDecimal** | The sum of the table&#39;s rows in the bucket. | [default to java.math.BigDecimal]
**remainder** | **java.math.BigDecimal** | The pool amount less the supplied sum, of either sign. Zero for a complete bucket. | [default to java.math.BigDecimal]
**complete** | **Boolean** | Whether the table declares the bucket complete. | [default to Boolean]
**remainderSharedBy** | **List&lt;String&gt;** | The investor records who shared the remainder. Empty when there was none. | [default to List<String>]

```java
import com.finbourne.lusid.model.PartnerAllocationTableBucketOutcome;
import java.util.*;
import java.lang.System;
import java.net.URI;

String Bucket = "example Bucket";
java.math.BigDecimal PoolAmount = new java.math.BigDecimal("100.00");
java.math.BigDecimal Supplied = new java.math.BigDecimal("100.00");
java.math.BigDecimal Remainder = new java.math.BigDecimal("100.00");
Boolean Complete = true;
List<String> RemainderSharedBy = new List<String>();


PartnerAllocationTableBucketOutcome partnerAllocationTableBucketOutcomeInstance = new PartnerAllocationTableBucketOutcome()
    .Bucket(Bucket)
    .PoolAmount(PoolAmount)
    .Supplied(Supplied)
    .Remainder(Remainder)
    .Complete(Complete)
    .RemainderSharedBy(RemainderSharedBy);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
