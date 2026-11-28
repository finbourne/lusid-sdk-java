# com.finbourne.lusid.model.ManagementFeeCurrencyTotals
The management fee totals over the partners charged in one currency.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**currency** | **String** | The currency these totals are in. | [default to String]
**gross** | **java.math.BigDecimal** | The fee before offsets, rounded to the minor unit of the currency the fee is charged in. | [default to java.math.BigDecimal]
**offset** | **java.math.BigDecimal** | The offset applied to the fee. | [default to java.math.BigDecimal]
**net** | **java.math.BigDecimal** | The fee after offsets. | [default to java.math.BigDecimal]
**carriedForward** | **java.math.BigDecimal** | Offset in excess of the fee, carried forward to the next period. | [default to java.math.BigDecimal]

```java
import com.finbourne.lusid.model.ManagementFeeCurrencyTotals;
import java.util.*;
import java.lang.System;
import java.net.URI;

String Currency = "example Currency";
java.math.BigDecimal Gross = new java.math.BigDecimal("100.00");
java.math.BigDecimal Offset = new java.math.BigDecimal("100.00");
java.math.BigDecimal Net = new java.math.BigDecimal("100.00");
java.math.BigDecimal CarriedForward = new java.math.BigDecimal("100.00");


ManagementFeeCurrencyTotals managementFeeCurrencyTotalsInstance = new ManagementFeeCurrencyTotals()
    .Currency(Currency)
    .Gross(Gross)
    .Offset(Offset)
    .Net(Net)
    .CarriedForward(CarriedForward);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
