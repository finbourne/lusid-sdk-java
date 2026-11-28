# com.finbourne.lusid.model.AggregateNumericTolerance

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**referenceSide** | **String** | Reference side (source of truth). Available values: Left, Right. | [default to String]
**absoluteThreshold** | **java.math.BigDecimal** | Numeric tolerance absolute value (allowable diff compared to the reference side value). | [optional] [default to java.math.BigDecimal]
**relativeThreshold** | **java.math.BigDecimal** | Allowed difference as a fraction of the reference side value, e.g. 0.01 allows a 1% difference. The fraction is applied to the magnitude of the reference value, so a negative reference is tolerated in the same way as a positive one. | [optional] [default to java.math.BigDecimal]
**thresholdPriority** | **String** | Whether to apply the GreaterOf or LesserOf the absoluteThreshold vs relativeThreshold. Required when both thresholds are provided; must be omitted when only one is. Available values: GreaterOf, LesserOf. | [optional] [default to String]
**offset** | **String** | How the threshold should be applied to the reference side value. Defaults to Either. Available values: Above, Below, Either. | [optional] [default to String]
**toleranceType** | **String** | Polymorphic discriminator. Supported types: CoreStringCross, CoreAttributeOptionality, CoreDateTolerance, Numeric, CoreMatchingSet. Available values: CoreStringCross, CoreAttributeOptionality, CoreDateTolerance, Numeric, CoreMatchingSet. | [default to String]
**ruleName** | **String** | The reference name of the rule that this tolerance relaxes. | [default to String]
**condition** | **String** | A condition over the core rule values of a pair, e.g. CoreRules[Currency].leftValue eq &#39;JPY&#39;. CoreRules[&lt;rule&gt;] without a side holds if it holds on either side. For each pair, the first numeric tolerance of the rule whose condition holds is the only one that applies. If its threshold rejects the difference, a later tolerance cannot accept it. If no condition holds, the values must agree exactly. Omit the condition to apply the tolerance to every pair. A rule can have at most one tolerance without a condition, and no two tolerances with the same condition. | [optional] [default to String]

```java
import com.finbourne.lusid.model.AggregateNumericTolerance;
import java.util.*;
import java.lang.System;
import java.net.URI;

String ReferenceSide = "example ReferenceSide";
@jakarta.annotation.Nullable java.math.BigDecimal AbsoluteThreshold = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable java.math.BigDecimal RelativeThreshold = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable String ThresholdPriority = "example ThresholdPriority";
@jakarta.annotation.Nullable String Offset = "example Offset";
String ToleranceType = "example ToleranceType";
String RuleName = "example RuleName";
@jakarta.annotation.Nullable String Condition = "example Condition";


AggregateNumericTolerance aggregateNumericToleranceInstance = new AggregateNumericTolerance()
    .ReferenceSide(ReferenceSide)
    .AbsoluteThreshold(AbsoluteThreshold)
    .RelativeThreshold(RelativeThreshold)
    .ThresholdPriority(ThresholdPriority)
    .Offset(Offset)
    .ToleranceType(ToleranceType)
    .RuleName(RuleName)
    .Condition(Condition);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
