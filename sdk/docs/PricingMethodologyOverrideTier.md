# com.finbourne.lusid.model.PricingMethodologyOverrideTier
The stored spread tier a fund manager chose to swing a valuation point's dealing price by.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**tierIndex** | **Integer** | The tier&#39;s position, counted from zero, among the outflow tiers for a Bid decision or the inflow tiers for an Offer decision, on the pricing methodology in force at the valuation point. | [default to Integer]
**lowerBoundExclusive** | **java.math.BigDecimal** | The tier&#39;s lower bound when the decision was taken. | [default to java.math.BigDecimal]
**upperBoundInclusive** | **java.math.BigDecimal** | The tier&#39;s upper bound when the decision was taken. Absent for an unbounded tier. | [optional] [default to java.math.BigDecimal]
**bps** | **java.math.BigDecimal** | The tier&#39;s spread when the decision was taken, in basis points. | [default to java.math.BigDecimal]

```java
import com.finbourne.lusid.model.PricingMethodologyOverrideTier;
import java.util.*;
import java.lang.System;
import java.net.URI;

Integer TierIndex = new Integer("100.00");
java.math.BigDecimal LowerBoundExclusive = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable java.math.BigDecimal UpperBoundInclusive = new java.math.BigDecimal("100.00");
java.math.BigDecimal Bps = new java.math.BigDecimal("100.00");


PricingMethodologyOverrideTier pricingMethodologyOverrideTierInstance = new PricingMethodologyOverrideTier()
    .TierIndex(TierIndex)
    .LowerBoundExclusive(LowerBoundExclusive)
    .UpperBoundInclusive(UpperBoundInclusive)
    .Bps(Bps);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
