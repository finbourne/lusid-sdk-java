# com.finbourne.lusid.model.AmortisationTakeOnTrueUp
The true-up a reference amortised cost for a tax lot, such as another system's at take-on, makes on its date:  LUSID's amortised cost for the lot less the reference.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**taxLotId** | **String** |  | [optional] [default to String]
**takeOnDate** | [**OffsetDateTime**](OffsetDateTime.md) |  | [optional] [default to OffsetDateTime]
**units** | **java.math.BigDecimal** |  | [optional] [default to java.math.BigDecimal]
**amortisedCost** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] [default to CurrencyAndAmount]
**referenceAmortisedCost** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] [default to CurrencyAndAmount]
**trueUp** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] [default to CurrencyAndAmount]
**trueUpPortfolioCcy** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] [default to CurrencyAndAmount]

```java
import com.finbourne.lusid.model.AmortisationTakeOnTrueUp;
import java.util.*;
import java.lang.System;
import java.net.URI;

@jakarta.annotation.Nullable String TaxLotId = "example TaxLotId";
OffsetDateTime TakeOnDate = OffsetDateTime.now();
java.math.BigDecimal Units = new java.math.BigDecimal("100.00");
CurrencyAndAmount AmortisedCost = new CurrencyAndAmount();
CurrencyAndAmount ReferenceAmortisedCost = new CurrencyAndAmount();
CurrencyAndAmount TrueUp = new CurrencyAndAmount();
CurrencyAndAmount TrueUpPortfolioCcy = new CurrencyAndAmount();


AmortisationTakeOnTrueUp amortisationTakeOnTrueUpInstance = new AmortisationTakeOnTrueUp()
    .TaxLotId(TaxLotId)
    .TakeOnDate(TakeOnDate)
    .Units(Units)
    .AmortisedCost(AmortisedCost)
    .ReferenceAmortisedCost(ReferenceAmortisedCost)
    .TrueUp(TrueUp)
    .TrueUpPortfolioCcy(TrueUpPortfolioCcy);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
