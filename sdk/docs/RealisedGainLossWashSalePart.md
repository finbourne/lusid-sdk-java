# com.finbourne.lusid.model.RealisedGainLossWashSalePart
The shares of a realised-gain/loss leg that carried one wash sale adjustment and one holding period. A leg has  one part unless the tax lot it closed held shares that replaced an earlier loss beside shares that did not.  All amounts are in the portfolio currency.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**units** | **java.math.BigDecimal** |  | [optional] [default to java.math.BigDecimal]
**proceeds** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] [default to CurrencyAndAmount]
**bookCost** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] [default to CurrencyAndAmount]
**adjustmentReleased** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] [default to CurrencyAndAmount]
**releasedWashSaleId** | **String** |  | [optional] [default to String]
**taxCost** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] [default to CurrencyAndAmount]
**disallowedLoss** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] [default to CurrencyAndAmount]
**allowedLoss** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] [default to CurrencyAndAmount]
**taxGainLoss** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] [default to CurrencyAndAmount]
**adjustedHoldingStartDate** | [**OffsetDateTime**](OffsetDateTime.md) |  | [optional] [default to OffsetDateTime]
**term** | **String** | Available values: Short, Long. | [optional] [default to String]
**status** | **String** | Available values: Final, Provisional. | [optional] [default to String]
**replacements** | [**List&lt;RealisedGainLossWashSaleReplacement&gt;**](RealisedGainLossWashSaleReplacement.md) |  | [optional] [default to List<RealisedGainLossWashSaleReplacement>]

```java
import com.finbourne.lusid.model.RealisedGainLossWashSalePart;
import java.util.*;
import java.lang.System;
import java.net.URI;

java.math.BigDecimal Units = new java.math.BigDecimal("100.00");
CurrencyAndAmount Proceeds = new CurrencyAndAmount();
CurrencyAndAmount BookCost = new CurrencyAndAmount();
CurrencyAndAmount AdjustmentReleased = new CurrencyAndAmount();
@jakarta.annotation.Nullable String ReleasedWashSaleId = "example ReleasedWashSaleId";
CurrencyAndAmount TaxCost = new CurrencyAndAmount();
CurrencyAndAmount DisallowedLoss = new CurrencyAndAmount();
CurrencyAndAmount AllowedLoss = new CurrencyAndAmount();
CurrencyAndAmount TaxGainLoss = new CurrencyAndAmount();
OffsetDateTime AdjustedHoldingStartDate = OffsetDateTime.now();
@jakarta.annotation.Nullable String Term = "example Term";
@jakarta.annotation.Nullable String Status = "example Status";
@jakarta.annotation.Nullable List<RealisedGainLossWashSaleReplacement> Replacements = new List<RealisedGainLossWashSaleReplacement>();


RealisedGainLossWashSalePart realisedGainLossWashSalePartInstance = new RealisedGainLossWashSalePart()
    .Units(Units)
    .Proceeds(Proceeds)
    .BookCost(BookCost)
    .AdjustmentReleased(AdjustmentReleased)
    .ReleasedWashSaleId(ReleasedWashSaleId)
    .TaxCost(TaxCost)
    .DisallowedLoss(DisallowedLoss)
    .AllowedLoss(AllowedLoss)
    .TaxGainLoss(TaxGainLoss)
    .AdjustedHoldingStartDate(AdjustedHoldingStartDate)
    .Term(Term)
    .Status(Status)
    .Replacements(Replacements);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
