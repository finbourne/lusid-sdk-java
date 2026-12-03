# com.finbourne.lusid.model.DeleteWithholdingTaxClaimDeadlineRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**fund** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**taxMarket** | **String** | The tax market the deadline applies to: the country of the instrument that paid the income, not the tax country of the holder. It is compared exactly and case-sensitively, and it is not trimmed. | [default to String]
**effectiveAt** | **String** | The effective datetime or cut label of the deadline. The deadline applies to a claim whose pay date is on or after the UTC date of this datetime. With the fund and the tax market it identifies the deadline: a later effectiveAt for the same fund and tax market supersedes it from that date. | [default to String]

```java
import com.finbourne.lusid.model.DeleteWithholdingTaxClaimDeadlineRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

ResourceId Fund = new ResourceId();
String TaxMarket = "example TaxMarket";
String EffectiveAt = "example EffectiveAt";


DeleteWithholdingTaxClaimDeadlineRequest deleteWithholdingTaxClaimDeadlineRequestInstance = new DeleteWithholdingTaxClaimDeadlineRequest()
    .Fund(Fund)
    .TaxMarket(TaxMarket)
    .EffectiveAt(EffectiveAt);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
