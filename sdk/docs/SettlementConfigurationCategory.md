# com.finbourne.lusid.model.SettlementConfigurationCategory

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**method** | **String** | The method of settlement for the movements of the relevant type(s). A value of Instructed means that such movements can only be settled with a SettlementInstruction. A value of Automatic means that such movements will settle automatically but a SettlementInstruction will still override automatic settlement. Available values: Automatic, Instructed. | [optional] [default to String]
**calculateInstructionToPortfolioRate** | **Boolean** | An optional flag that allows for the calculation of the instruction to portfolio rate for instructions with settlement category CashSettlement or DeferredCashReceipt, if it is not provided on the settlement instruction. Defaults to false if not specified. | [optional] [default to Boolean]
**calculateInLieuSettlementAmount** | **Boolean** | An optional flag that allows for the calculation of the in lieu amount for instructions with settlement category CashSettlement or DeferredCashReceipt, if it is not provided on the settlement instruction. Defaults to false if not specified. | [optional] [default to Boolean]
**methodOverride** | [**SettlementConfigurationMethodOverride**](SettlementConfigurationMethodOverride.md) |  | [optional] [default to SettlementConfigurationMethodOverride]
**calculateTradeDateToSettlementFxPnL** | **Boolean** | An optional flag that allows for the calculation of the in lieu amount for instructions with settlement category CashSettlement or DeferredCashReceipt, if it is not provided on the settlement instruction. Defaults to false if not specified. | [optional] [default to Boolean]
**tolerance** | [**SettlementConfigurationTolerance**](SettlementConfigurationTolerance.md) |  | [optional] [default to SettlementConfigurationTolerance]
**differencesHandledBy** | **String** | What handles a difference between the amount due and the amount settled. Can be set on DeferredCashReceipt only. Defaults to SettlementTolerance if not specified. A tolerance cannot be set with a value of WhtReclaimLifecycle. A value given when the portfolio is created is recorded as chosen. On an update, a value is recorded as chosen only if it differs from the one in force. Available values: SettlementTolerance, WhtReclaimLifecycle. | [optional] [default to String]

```java
import com.finbourne.lusid.model.SettlementConfigurationCategory;
import java.util.*;
import java.lang.System;
import java.net.URI;

@jakarta.annotation.Nullable String Method = "example Method";
Boolean CalculateInstructionToPortfolioRate = true;
Boolean CalculateInLieuSettlementAmount = true;
SettlementConfigurationMethodOverride MethodOverride = new SettlementConfigurationMethodOverride();
Boolean CalculateTradeDateToSettlementFxPnL = true;
SettlementConfigurationTolerance Tolerance = new SettlementConfigurationTolerance();
@jakarta.annotation.Nullable String DifferencesHandledBy = "example DifferencesHandledBy";


SettlementConfigurationCategory settlementConfigurationCategoryInstance = new SettlementConfigurationCategory()
    .Method(Method)
    .CalculateInstructionToPortfolioRate(CalculateInstructionToPortfolioRate)
    .CalculateInLieuSettlementAmount(CalculateInLieuSettlementAmount)
    .MethodOverride(MethodOverride)
    .CalculateTradeDateToSettlementFxPnL(CalculateTradeDateToSettlementFxPnL)
    .Tolerance(Tolerance)
    .DifferencesHandledBy(DifferencesHandledBy);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
