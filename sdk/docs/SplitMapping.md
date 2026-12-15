# com.finbourne.lusid.model.SplitMapping

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**transactionClasses** | **List&lt;String&gt;** |  | [default to List<String>]
**bucketSet** | **String** |  | [default to String]
**components** | **Map&lt;String, String&gt;** |  | [default to Map<String, String>]
**totalRateRounding** | [**SplitRateRounding**](SplitRateRounding.md) |  | [optional] [default to SplitRateRounding]
**postDilutionToFund** | **Boolean** |  | [optional] [default to Boolean]
**variants** | **Map&lt;String, String&gt;** |  | [optional] [default to Map<String, String>]
**postRoundingToFund** | **Boolean** |  | [optional] [default to Boolean]

```java
import com.finbourne.lusid.model.SplitMapping;
import java.util.*;
import java.lang.System;
import java.net.URI;

List<String> TransactionClasses = new List<String>();
String BucketSet = "example BucketSet";
Map<String, String> Components = new Map<String, String>();
SplitRateRounding TotalRateRounding = new SplitRateRounding();
@jakarta.annotation.Nullable Boolean PostDilutionToFund = true;
@jakarta.annotation.Nullable Map<String, String> Variants = new Map<String, String>();
@jakarta.annotation.Nullable Boolean PostRoundingToFund = true;


SplitMapping splitMappingInstance = new SplitMapping()
    .TransactionClasses(TransactionClasses)
    .BucketSet(BucketSet)
    .Components(Components)
    .TotalRateRounding(TotalRateRounding)
    .PostDilutionToFund(PostDilutionToFund)
    .Variants(Variants)
    .PostRoundingToFund(PostRoundingToFund);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
