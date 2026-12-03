# com.finbourne.lusid.model.UpsertWithholdingTaxClaimDeadlineRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**fund** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**taxMarket** | **String** | The tax market the deadline applies to: the country of the instrument that paid the income, not the tax country of the holder. It is compared exactly and case-sensitively, and it is not trimmed. | [default to String]
**effectiveAt** | **String** | The effective datetime or cut label of the deadline. The deadline applies to a claim whose pay date is on or after the UTC date of this datetime. With the fund and the tax market it identifies the deadline: a later effectiveAt for the same fund and tax market supersedes it from that date. | [default to String]
**deadlineMonths** | **Integer** | A withholding tax reclaim claim expires this whole number of months after its pay date, or after the end of the calendar year of its pay date, as the deadline basis says. It is from 0 to 1200. | [default to Integer]
**deadlineBasis** | **String** | The date the months count from: PayDate, the pay date of the claim, or EndOfPayDateYear, the end of the calendar year of the pay date. Available values: PayDate, EndOfPayDateYear. | [default to String]

```java
import com.finbourne.lusid.model.UpsertWithholdingTaxClaimDeadlineRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

ResourceId Fund = new ResourceId();
String TaxMarket = "example TaxMarket";
String EffectiveAt = "example EffectiveAt";
Integer DeadlineMonths = new Integer("100.00");
String DeadlineBasis = "example DeadlineBasis";


UpsertWithholdingTaxClaimDeadlineRequest upsertWithholdingTaxClaimDeadlineRequestInstance = new UpsertWithholdingTaxClaimDeadlineRequest()
    .Fund(Fund)
    .TaxMarket(TaxMarket)
    .EffectiveAt(EffectiveAt)
    .DeadlineMonths(DeadlineMonths)
    .DeadlineBasis(DeadlineBasis);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
