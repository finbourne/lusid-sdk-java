# com.finbourne.lusid.model.SecurityOfferConstituent

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**newInstrument** | [**NewInstrument**](NewInstrument.md) |  | [default to NewInstrument]
**unitsRatio** | [**UnitsRatio**](UnitsRatio.md) |  | [default to UnitsRatio]
**settlementDate** | [**OffsetDateTime**](OffsetDateTime.md) |  | [default to OffsetDateTime]
**minPieceSize** | **java.math.BigDecimal** |  | [optional] [default to java.math.BigDecimal]
**minIncrement** | **java.math.BigDecimal** |  | [optional] [default to java.math.BigDecimal]
**costAllocationFactor** | **java.math.BigDecimal** | Optional. The share of the cost of the old holding that is carried to this constituent, from 0 to 1. Only supported on a BankruptcyEvent. Supply it on every security constituent of the election or on none. Without a cash constituent the factors must add up to 1 (within 0.000001). With a cash constituent the cash share of the cost is 1 minus the sum of the factors. Without it the cost is split by the units each constituent delivers. | [optional] [default to java.math.BigDecimal]

```java
import com.finbourne.lusid.model.SecurityOfferConstituent;
import java.util.*;
import java.lang.System;
import java.net.URI;

NewInstrument NewInstrument = new NewInstrument();
UnitsRatio UnitsRatio = new UnitsRatio();
OffsetDateTime SettlementDate = OffsetDateTime.now();
@jakarta.annotation.Nullable java.math.BigDecimal MinPieceSize = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable java.math.BigDecimal MinIncrement = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable java.math.BigDecimal CostAllocationFactor = new java.math.BigDecimal("100.00");


SecurityOfferConstituent securityOfferConstituentInstance = new SecurityOfferConstituent()
    .NewInstrument(NewInstrument)
    .UnitsRatio(UnitsRatio)
    .SettlementDate(SettlementDate)
    .MinPieceSize(MinPieceSize)
    .MinIncrement(MinIncrement)
    .CostAllocationFactor(CostAllocationFactor);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
