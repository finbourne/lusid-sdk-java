# com.finbourne.lusid.model.TransactionTypeCalculation

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **String** | The type of calculation to perform | [default to String]
**side** | **String** | The side to which the calculation is applied. For a PriceComponents calculation, the optional gross side: the residual is that side&#39;s amount less the total of the price components. Omit it when the type has no residual, such as a distribution. | [optional] [default to String]
**formula** | **String** | The formula used to derive the total consideration amount when it is not provided on the transaction | [optional] [default to String]
**transactionFeeId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**transactionFeeCapitalisation** | [**TransactionFeeCapitalisation**](TransactionFeeCapitalisation.md) |  | [optional] [default to TransactionFeeCapitalisation]
**units** | **String** | The units the per-unit price component rates are multiplied by. Only valid on PriceComponents calculations. Available values: Transaction (the transaction&#39;s units, the default) or UnitsInIssue (the share class&#39;s units in issue at the valuation point). Available values: Transaction, UnitsInIssue. | [optional] [default to String]

```java
import com.finbourne.lusid.model.TransactionTypeCalculation;
import java.util.*;
import java.lang.System;
import java.net.URI;

String Type = "example Type";
@jakarta.annotation.Nullable String Side = "example Side";
@jakarta.annotation.Nullable String Formula = "example Formula";
ResourceId TransactionFeeId = new ResourceId();
TransactionFeeCapitalisation TransactionFeeCapitalisation = new TransactionFeeCapitalisation();
@jakarta.annotation.Nullable String Units = "example Units";


TransactionTypeCalculation transactionTypeCalculationInstance = new TransactionTypeCalculation()
    .Type(Type)
    .Side(Side)
    .Formula(Formula)
    .TransactionFeeId(TransactionFeeId)
    .TransactionFeeCapitalisation(TransactionFeeCapitalisation)
    .Units(Units);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
