# com.finbourne.lusid.model.TaxpayerScopeTaxYearEnd
The last day of a taxpayer's tax year, as a month and a day of that month.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**month** | **Integer** | The month of the last day of the tax year, from 1 to 12. | [default to Integer]
**day** | **Integer** | The day of the month of the last day of the tax year. It must be a day the month has in every year, so 29 February is not accepted. 28 February means the last day of February, so a tax year that ends in February ends on 29 February in a leap year. A 52-53 week tax year cannot be stored. | [default to Integer]

```java
import com.finbourne.lusid.model.TaxpayerScopeTaxYearEnd;
import java.util.*;
import java.lang.System;
import java.net.URI;

Integer Month = new Integer("100.00");
Integer Day = new Integer("100.00");


TaxpayerScopeTaxYearEnd taxpayerScopeTaxYearEndInstance = new TaxpayerScopeTaxYearEnd()
    .Month(Month)
    .Day(Day);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
