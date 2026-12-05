# com.finbourne.lusid.model.SettlementConfigurationTolerance

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**absoluteAmount** | **java.math.BigDecimal** | The largest difference tolerated, as an amount in the settlement currency. Must not be negative. | [optional] [default to java.math.BigDecimal]
**percentage** | **java.math.BigDecimal** | The largest difference tolerated, as a fraction of the amount due, so that 0.0001 is 0.01%. Must be between 0 and 1. | [optional] [default to java.math.BigDecimal]
**differenceMovementName** | **String** | The movement name on the journal entry line that books a difference within the tolerance. Required if either the absolute amount or the percentage is greater than zero. | [optional] [default to String]

```java
import com.finbourne.lusid.model.SettlementConfigurationTolerance;
import java.util.*;
import java.lang.System;
import java.net.URI;

@jakarta.annotation.Nullable java.math.BigDecimal AbsoluteAmount = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable java.math.BigDecimal Percentage = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable String DifferenceMovementName = "example DifferenceMovementName";


SettlementConfigurationTolerance settlementConfigurationToleranceInstance = new SettlementConfigurationTolerance()
    .AbsoluteAmount(AbsoluteAmount)
    .Percentage(Percentage)
    .DifferenceMovementName(DifferenceMovementName);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
