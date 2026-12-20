# com.finbourne.lusid.model.AmortisationComponents
An amount of amortisation and the components it falls under: premium, original issue discount, market discount and  acquisition premium. The components add up to the total.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**total** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] [default to CurrencyAndAmount]
**premium** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] [default to CurrencyAndAmount]
**originalIssueDiscount** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] [default to CurrencyAndAmount]
**marketDiscount** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] [default to CurrencyAndAmount]
**acquisitionPremium** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] [default to CurrencyAndAmount]

```java
import com.finbourne.lusid.model.AmortisationComponents;
import java.util.*;
import java.lang.System;
import java.net.URI;

CurrencyAndAmount Total = new CurrencyAndAmount();
CurrencyAndAmount Premium = new CurrencyAndAmount();
CurrencyAndAmount OriginalIssueDiscount = new CurrencyAndAmount();
CurrencyAndAmount MarketDiscount = new CurrencyAndAmount();
CurrencyAndAmount AcquisitionPremium = new CurrencyAndAmount();


AmortisationComponents amortisationComponentsInstance = new AmortisationComponents()
    .Total(Total)
    .Premium(Premium)
    .OriginalIssueDiscount(OriginalIssueDiscount)
    .MarketDiscount(MarketDiscount)
    .AcquisitionPremium(AcquisitionPremium);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
