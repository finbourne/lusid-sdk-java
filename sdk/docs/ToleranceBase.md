# com.finbourne.lusid.model.ToleranceBase
Base class for the tolerances that relax how strictly a matching rule compares its two sides. Polymorphic  by ToleranceType; each supported type has a corresponding inherited class.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**toleranceType** | **String** | Polymorphic discriminator. Supported types: CoreStringCross, CoreAttributeOptionality, CoreDateTolerance, Numeric, CoreMatchingSet. Available values: CoreStringCross, CoreAttributeOptionality, CoreDateTolerance, Numeric, CoreMatchingSet. | [default to String]
**referenceSide** | **String** | Reference side (source of truth). Available values: Left, Right, Either. | [default to String]
**absoluteThreshold** | **java.math.BigDecimal** | Numeric tolerance absolute value (allowable diff compared to the reference side value). | [optional] [default to java.math.BigDecimal]
**relativeThreshold** | **java.math.BigDecimal** | Allowed difference as a fraction of the reference side value, e.g. 0.01 allows a 1% difference. The fraction is applied to the magnitude of the reference value, so a negative reference is tolerated in the same way as a positive one. | [optional] [default to java.math.BigDecimal]
**thresholdPriority** | **String** | Whether to apply the GreaterOf or LesserOf the absoluteThreshold vs relativeThreshold. Required when both thresholds are provided; must be omitted when only one is. Available values: GreaterOf, LesserOf. | [optional] [default to String]
**offset** | **String** | How the interval should be applied to the reference side value. Defaults to Either. Available values: Earlier, Later, Either. | [optional] [default to String]
**ruleName** | **String** | The reference name of the rule that this tolerance relaxes. | [default to String]
**condition** | **String** | A condition over the core rule values of a pair, e.g. CoreRules[Currency].leftValue eq &#39;JPY&#39;. CoreRules[&lt;rule&gt;] without a side holds if it holds on either side. For each pair, the first numeric tolerance of the rule whose condition holds is the only one that applies. If its threshold rejects the difference, a later tolerance cannot accept it. If no condition holds, the values must agree exactly. Omit the condition to apply the tolerance to every pair. A rule can have at most one tolerance without a condition, and no two tolerances with the same condition. | [optional] [default to String]
**optionalSide** | **String** | Which side is allowed to have no value while still attempting to match. Defaults to Either. Available values: Left, Right, Either. | [optional] [default to String]
**interval** | **String** | The allowed tolerance for date time core rule values. An ISO 8601 period of years, months, days, hours, minutes and seconds (P[n]Y[n]M[n]DT[n]H[n]M[n]S), e.g. P1D, P7D, PT12H or PT0.5S. Only the seconds can carry a fraction, to six places. Weeks are not supported: write P7D for P1W. Must be greater than zero, with no negative component. Evaluated in UTC, so P1D is exactly 24 hours. | [default to String]
**ruleNames** | **List&lt;String&gt;** | The core rules in the set, at least 2 and each once. The set pairs two items if at least one rule has a value on both sides and the values agree, and no rule has two values that differ. A rule with no value on one or both sides is ignored. No other core tolerance can name a rule of the set. | [default to List<String>]
**referenceValue** | **String** | The value for the reference side. | [default to String]
**crossValue** | **String** | The value for the side other than the reference one. | [default to String]

```java
import com.finbourne.lusid.model.ToleranceBase;
import java.util.*;
import java.lang.System;
import java.net.URI;

// Example with AggregateNumericTolerance ToleranceBase
AggregateNumericTolerance toleranceBase = new AggregateNumericTolerance();
toleranceBase.setType(AggregateNumericTolerance.TypeEnum.AGGREGATENUMERICTOLERANCE);
ToleranceBase config = new ToleranceBase(toleranceBase);

```
 See all compatible oneOf types with ToleranceBase
* [AggregateNumericTolerance](./AggregateNumericTolerance.md)

* [CoreAttributeOptionalityTolerance](./CoreAttributeOptionalityTolerance.md)

* [CoreDateTolerance](./CoreDateTolerance.md)

* [CoreMatchingSetTolerance](./CoreMatchingSetTolerance.md)

* [CoreStringCrossTolerance](./CoreStringCrossTolerance.md)


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
