# com.finbourne.lusid.model.FullCallEvent
Full call (MCAL): the issuer redeems the whole outstanding amount of a security before its final maturity, at a  price per unit plus the accrued interest owed. Mandatory, with no elections: the whole eligible holding is redeemed.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**effectiveDate** | [**OffsetDateTime**](OffsetDateTime.md) | The date the called units are redeemed.  This is a required field, unless otherwise supplied via \&quot;EventDateStamps\&quot; in  the instrument event upsert request. | [optional] [default to OffsetDateTime]
**currency** | **String** | The currency of the redemption. | [default to String]
**pricePerUnit** | **java.math.BigDecimal** | The price each unit is redeemed at. Optional: a make-whole call can be loaded before its price is set, and is  stored as economically incomplete until it is. Greater than 0 when supplied. | [optional] [default to java.math.BigDecimal]
**accruedInterestPerUnit** | **java.math.BigDecimal** | The unpaid accrued interest repaid with the redemption, per unit. Optional: if left empty, it is resolved from  the accrued interest owed on the effectiveDate, which may require additional market data. Not negative when  supplied. | [optional] [default to java.math.BigDecimal]

```java
import com.finbourne.lusid.model.FullCallEvent;
import java.util.*;
import java.lang.System;
import java.net.URI;

OffsetDateTime EffectiveDate = OffsetDateTime.now();
String Currency = "example Currency";
@jakarta.annotation.Nullable java.math.BigDecimal PricePerUnit = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable java.math.BigDecimal AccruedInterestPerUnit = new java.math.BigDecimal("100.00");


FullCallEvent fullCallEventInstance = new FullCallEvent()
    .EffectiveDate(EffectiveDate)
    .Currency(Currency)
    .PricePerUnit(PricePerUnit)
    .AccruedInterestPerUnit(AccruedInterestPerUnit);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
