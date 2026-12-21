# com.finbourne.lusid.model.RealisedGainLossWashSale
The US wash sale figures the engine worked for a realised-gain/loss leg of a portfolio elected into the  UsWashSales loss deferral regime: the loss disallowed and the loss that stands, the tax cost and the tax gain  or loss, whether the figures can still change, and the parts of the leg with their holding period and the  shares that replaced them. The leg's own cost and realised figures are the book figures and are not changed.  All amounts are in the portfolio currency.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**disallowedLoss** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] [default to CurrencyAndAmount]
**allowedLoss** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] [default to CurrencyAndAmount]
**adjustmentReleased** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] [default to CurrencyAndAmount]
**taxCost** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] [default to CurrencyAndAmount]
**taxGainLoss** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] [default to CurrencyAndAmount]
**status** | **String** | Available values: Final, Provisional. | [optional] [default to String]
**parts** | [**List&lt;RealisedGainLossWashSalePart&gt;**](RealisedGainLossWashSalePart.md) |  | [optional] [default to List<RealisedGainLossWashSalePart>]

```java
import com.finbourne.lusid.model.RealisedGainLossWashSale;
import java.util.*;
import java.lang.System;
import java.net.URI;

CurrencyAndAmount DisallowedLoss = new CurrencyAndAmount();
CurrencyAndAmount AllowedLoss = new CurrencyAndAmount();
CurrencyAndAmount AdjustmentReleased = new CurrencyAndAmount();
CurrencyAndAmount TaxCost = new CurrencyAndAmount();
CurrencyAndAmount TaxGainLoss = new CurrencyAndAmount();
@jakarta.annotation.Nullable String Status = "example Status";
@jakarta.annotation.Nullable List<RealisedGainLossWashSalePart> Parts = new List<RealisedGainLossWashSalePart>();


RealisedGainLossWashSale realisedGainLossWashSaleInstance = new RealisedGainLossWashSale()
    .DisallowedLoss(DisallowedLoss)
    .AllowedLoss(AllowedLoss)
    .AdjustmentReleased(AdjustmentReleased)
    .TaxCost(TaxCost)
    .TaxGainLoss(TaxGainLoss)
    .Status(Status)
    .Parts(Parts);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
