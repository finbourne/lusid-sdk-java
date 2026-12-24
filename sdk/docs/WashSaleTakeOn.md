# com.finbourne.lusid.model.WashSaleTakeOn
What a tax-lot taken on by a portfolio elected into the UsWashSales loss deferral regime already carries under  the US wash sale rule: the disallowed losses sitting in its shares and the date their holding period runs from

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**adjustment** | **java.math.BigDecimal** |  | [default to java.math.BigDecimal]
**holdingStartDate** | [**OffsetDateTime**](OffsetDateTime.md) |  | [optional] [default to OffsetDateTime]

```java
import com.finbourne.lusid.model.WashSaleTakeOn;
import java.util.*;
import java.lang.System;
import java.net.URI;

java.math.BigDecimal Adjustment = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable OffsetDateTime HoldingStartDate = OffsetDateTime.now();


WashSaleTakeOn washSaleTakeOnInstance = new WashSaleTakeOn()
    .Adjustment(Adjustment)
    .HoldingStartDate(HoldingStartDate);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
