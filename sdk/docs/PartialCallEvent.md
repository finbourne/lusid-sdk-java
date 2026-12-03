# com.finbourne.lusid.model.PartialCallEvent
Partial call (PCAL): the issuer redeems part of the outstanding amount of a security before its final maturity, at  a price per unit plus the accrued interest owed on the redeemed units. Mandatory, with no elections: each holding is  redeemed by redemptionPercentage, and the rest of it is retained.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**effectiveDate** | [**OffsetDateTime**](OffsetDateTime.md) | The date the called units are redeemed.  This is a required field, unless otherwise supplied via \&quot;EventDateStamps\&quot; in  the instrument event upsert request. | [optional] [default to OffsetDateTime]
**currency** | **String** | The currency of the redemption. | [default to String]
**redemptionPercentage** | **java.math.BigDecimal** | The fraction of each holding that is redeemed, where 0.25 redeems 25%. Greater than 0 and less than 1: a call  of the whole holding is a FullCallEvent. | [default to java.math.BigDecimal]
**pricePerUnit** | **java.math.BigDecimal** | The price each unit is redeemed at. Optional: the call can be loaded before its price is set, and is stored as  economically incomplete until it is. Greater than 0 when supplied. | [optional] [default to java.math.BigDecimal]
**accruedInterestPerUnit** | **java.math.BigDecimal** | The unpaid accrued interest repaid with the redemption, per redeemed unit. Optional: if left empty, it is  resolved from the accrued interest owed on the effectiveDate, which may require additional market data. Not  negative when supplied. | [optional] [default to java.math.BigDecimal]

```java
import com.finbourne.lusid.model.PartialCallEvent;
import java.util.*;
import java.lang.System;
import java.net.URI;

OffsetDateTime EffectiveDate = OffsetDateTime.now();
String Currency = "example Currency";
java.math.BigDecimal RedemptionPercentage = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable java.math.BigDecimal PricePerUnit = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable java.math.BigDecimal AccruedInterestPerUnit = new java.math.BigDecimal("100.00");


PartialCallEvent partialCallEventInstance = new PartialCallEvent()
    .EffectiveDate(EffectiveDate)
    .Currency(Currency)
    .RedemptionPercentage(RedemptionPercentage)
    .PricePerUnit(PricePerUnit)
    .AccruedInterestPerUnit(AccruedInterestPerUnit);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
