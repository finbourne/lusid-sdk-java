# com.finbourne.lusid.model.SettlementToleranceInForce
The settlement tolerance in force on a settlement leg, and the limit every instruction on the leg is tested against.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**limit** | **java.math.BigDecimal** | The largest difference an instruction may have from the bucket&#39;s open balance and still close the bucket, in the bucket&#39;s settlement currency. For a percentage, the percentage of the bucket&#39;s full contractual amount, or for a strategy-tagged transaction of the full contractual amount of all its splits together, so it does not change as instructions settle part of the bucket. When both limits are set, the lower of the two. Zero when the tolerance allows no difference. The same figure as the thresholdAmount of an instruction&#39;s toleranceOutcome on the bucket, except where transactions share an alternative matching id: an instruction that names the shared id is tested against the limit on their combined amount, while each bucket shows the limit on its own. | [optional] [default to java.math.BigDecimal]
**basis** | **String** | The limit that binds, which is the lower of the two when both are set: &#39;Absolute&#39; or &#39;Percentage&#39;. Available values: Absolute, Percentage. | [optional] [default to String]
**differenceMovementName** | **String** | The movement name of the journal entry line that books a difference within the tolerance. | [optional] [default to String]

```java
import com.finbourne.lusid.model.SettlementToleranceInForce;
import java.util.*;
import java.lang.System;
import java.net.URI;

java.math.BigDecimal Limit = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable String Basis = "example Basis";
@jakarta.annotation.Nullable String DifferenceMovementName = "example DifferenceMovementName";


SettlementToleranceInForce settlementToleranceInForceInstance = new SettlementToleranceInForce()
    .Limit(Limit)
    .Basis(Basis)
    .DifferenceMovementName(DifferenceMovementName);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
