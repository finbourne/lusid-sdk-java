# com.finbourne.lusid.model.RecognisedLotAmortisation
The amortisation one tax lot recognised on a recognition date, on the units it held, in the holding currency and  in the portfolio currency at its cost rate, with the lot's acquisition date and the cost of those units.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**taxLotId** | **String** |  | [optional] [default to String]
**units** | **java.math.BigDecimal** |  | [optional] [default to java.math.BigDecimal]
**amortisation** | [**AmortisationComponents**](AmortisationComponents.md) |  | [optional] [default to AmortisationComponents]
**amortisationPortfolioCcy** | [**AmortisationComponents**](AmortisationComponents.md) |  | [optional] [default to AmortisationComponents]
**acquisitionDate** | [**OffsetDateTime**](OffsetDateTime.md) |  | [optional] [default to OffsetDateTime]
**cost** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] [default to CurrencyAndAmount]
**costPortfolioCcy** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] [default to CurrencyAndAmount]

```java
import com.finbourne.lusid.model.RecognisedLotAmortisation;
import java.util.*;
import java.lang.System;
import java.net.URI;

@jakarta.annotation.Nullable String TaxLotId = "example TaxLotId";
java.math.BigDecimal Units = new java.math.BigDecimal("100.00");
AmortisationComponents Amortisation = new AmortisationComponents();
AmortisationComponents AmortisationPortfolioCcy = new AmortisationComponents();
OffsetDateTime AcquisitionDate = OffsetDateTime.now();
CurrencyAndAmount Cost = new CurrencyAndAmount();
CurrencyAndAmount CostPortfolioCcy = new CurrencyAndAmount();


RecognisedLotAmortisation recognisedLotAmortisationInstance = new RecognisedLotAmortisation()
    .TaxLotId(TaxLotId)
    .Units(Units)
    .Amortisation(Amortisation)
    .AmortisationPortfolioCcy(AmortisationPortfolioCcy)
    .AcquisitionDate(AcquisitionDate)
    .Cost(Cost)
    .CostPortfolioCcy(CostPortfolioCcy);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
