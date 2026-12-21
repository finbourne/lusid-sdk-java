# com.finbourne.lusid.model.RealisedGainLossWashSaleReplacement
The shares of one acquisition that replaced shares sold at a loss under the US wash sale rule, and the loss  moved into them.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**washSaleId** | **String** |  | [optional] [default to String]
**transactionId** | **String** |  | [optional] [default to String]
**taxLotId** | **String** |  | [optional] [default to String]
**acquisitionDate** | [**OffsetDateTime**](OffsetDateTime.md) |  | [optional] [default to OffsetDateTime]
**daysFromDisposal** | **Integer** |  | [optional] [default to Integer]
**units** | **java.math.BigDecimal** |  | [optional] [default to java.math.BigDecimal]
**disallowedLoss** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] [default to CurrencyAndAmount]
**adjustedHoldingStartDate** | [**OffsetDateTime**](OffsetDateTime.md) |  | [optional] [default to OffsetDateTime]

```java
import com.finbourne.lusid.model.RealisedGainLossWashSaleReplacement;
import java.util.*;
import java.lang.System;
import java.net.URI;

@jakarta.annotation.Nullable String WashSaleId = "example WashSaleId";
@jakarta.annotation.Nullable String TransactionId = "example TransactionId";
@jakarta.annotation.Nullable String TaxLotId = "example TaxLotId";
OffsetDateTime AcquisitionDate = OffsetDateTime.now();
Integer DaysFromDisposal = new Integer("100.00");
java.math.BigDecimal Units = new java.math.BigDecimal("100.00");
CurrencyAndAmount DisallowedLoss = new CurrencyAndAmount();
OffsetDateTime AdjustedHoldingStartDate = OffsetDateTime.now();


RealisedGainLossWashSaleReplacement realisedGainLossWashSaleReplacementInstance = new RealisedGainLossWashSaleReplacement()
    .WashSaleId(WashSaleId)
    .TransactionId(TransactionId)
    .TaxLotId(TaxLotId)
    .AcquisitionDate(AcquisitionDate)
    .DaysFromDisposal(DaysFromDisposal)
    .Units(Units)
    .DisallowedLoss(DisallowedLoss)
    .AdjustedHoldingStartDate(AdjustedHoldingStartDate);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
