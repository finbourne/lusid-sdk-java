# com.finbourne.lusid.model.SettlementToleranceOutcome
How a settlement instruction compared with the settlement tolerance in force on its leg.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**toleranceDifference** | **java.math.BigDecimal** | The instruction&#39;s amount less the leg&#39;s open balance before it, in the leg&#39;s settlement currency. For a strategy-tagged transaction, the whole instruction less the whole open balance. | [optional] [default to java.math.BigDecimal]
**direction** | **String** | &#39;Shortfall&#39; when less cash moved than was owed, &#39;Excess&#39; when more did. Empty when the difference is zero. Available values: Shortfall, Excess. | [optional] [default to String]
**reason** | **String** | &#39;WithinTolerance&#39; when the instruction closed the leg, exactly or within the tolerance, &#39;AboveTolerance&#39; when the difference is above the tolerance and the leg stays open, &#39;NotApplied&#39; when the instruction does not apply the tolerance, or &#39;ZeroTolerance&#39; when the tolerance in force allows no difference. A strategy&#39;s part of an instruction that matches the whole but not its own leg, by rounding, reads &#39;NotApplied&#39; or &#39;ZeroTolerance&#39;. Available values: WithinTolerance, AboveTolerance, NotApplied, ZeroTolerance. | [optional] [default to String]
**thresholdAmount** | **java.math.BigDecimal** | The largest difference the tolerance allows on the leg, in the leg&#39;s settlement currency. For a percentage, the percentage of the leg&#39;s full contractual amount. When both limits are set, the lower of the two. | [optional] [default to java.math.BigDecimal]
**thresholdBasis** | **String** | The limit that binds, which is the lower of the two when both are set: &#39;Absolute&#39; or &#39;Percentage&#39;. Available values: Absolute, Percentage. | [optional] [default to String]

```java
import com.finbourne.lusid.model.SettlementToleranceOutcome;
import java.util.*;
import java.lang.System;
import java.net.URI;

java.math.BigDecimal ToleranceDifference = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable String Direction = "example Direction";
@jakarta.annotation.Nullable String Reason = "example Reason";
java.math.BigDecimal ThresholdAmount = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable String ThresholdBasis = "example ThresholdBasis";


SettlementToleranceOutcome settlementToleranceOutcomeInstance = new SettlementToleranceOutcome()
    .ToleranceDifference(ToleranceDifference)
    .Direction(Direction)
    .Reason(Reason)
    .ThresholdAmount(ThresholdAmount)
    .ThresholdBasis(ThresholdBasis);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
