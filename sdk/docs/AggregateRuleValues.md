# com.finbourne.lusid.model.AggregateRuleValues
An aggregate matching rule and its values. The difference is the measured magnitude compared against  any applied tolerance.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ruleName** | **String** | The name of the rule. | [default to String]
**leftValue** | **String** | The left-side value. | [optional] [default to String]
**rightValue** | **String** | The right-side value. | [optional] [default to String]
**difference** | **String** | The unsigned size of the difference: ABS(leftValue - rightValue) for a number, the Levenshtein distance for a string, days for a date, 0 or 1 for a boolean. Null if neither side has a value. | [optional] [default to String]
**appliedTolerance** | [**ToleranceBase**](ToleranceBase.md) |  | [optional] [default to ToleranceBase]

```java
import com.finbourne.lusid.model.AggregateRuleValues;
import java.util.*;
import java.lang.System;
import java.net.URI;

String RuleName = "example RuleName";
@jakarta.annotation.Nullable String LeftValue = "example LeftValue";
@jakarta.annotation.Nullable String RightValue = "example RightValue";
@jakarta.annotation.Nullable String Difference = "example Difference";
ToleranceBase AppliedTolerance = new ToleranceBase();


AggregateRuleValues aggregateRuleValuesInstance = new AggregateRuleValues()
    .RuleName(RuleName)
    .LeftValue(LeftValue)
    .RightValue(RightValue)
    .Difference(Difference)
    .AppliedTolerance(AppliedTolerance);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
