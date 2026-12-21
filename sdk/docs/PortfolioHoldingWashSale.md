# com.finbourne.lusid.model.PortfolioHoldingWashSale
What a holding of a portfolio elected into the UsWashSales loss deferral regime carries for tax beside its  book figures: the disallowed losses sitting in its shares, its tax cost, and the date the holding period of  those shares runs from. The holding's own cost and purchase date are not changed. All amounts are in the  portfolio currency.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**adjustment** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] [default to CurrencyAndAmount]
**taxCost** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] [default to CurrencyAndAmount]
**adjustedUnits** | **java.math.BigDecimal** |  | [optional] [default to java.math.BigDecimal]
**adjustedHoldingStartDate** | [**OffsetDateTime**](OffsetDateTime.md) |  | [optional] [default to OffsetDateTime]

```java
import com.finbourne.lusid.model.PortfolioHoldingWashSale;
import java.util.*;
import java.lang.System;
import java.net.URI;

CurrencyAndAmount Adjustment = new CurrencyAndAmount();
CurrencyAndAmount TaxCost = new CurrencyAndAmount();
java.math.BigDecimal AdjustedUnits = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable OffsetDateTime AdjustedHoldingStartDate = OffsetDateTime.now();


PortfolioHoldingWashSale portfolioHoldingWashSaleInstance = new PortfolioHoldingWashSale()
    .Adjustment(Adjustment)
    .TaxCost(TaxCost)
    .AdjustedUnits(AdjustedUnits)
    .AdjustedHoldingStartDate(AdjustedHoldingStartDate);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
