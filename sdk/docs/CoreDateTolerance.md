# com.finbourne.lusid.model.CoreDateTolerance

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**referenceSide** | **String** | Reference side (source of truth). Available values: Left, Right. | [default to String]
**interval** | **String** | The allowed tolerance for date time core rule values. An ISO 8601 period of years, months, days, hours, minutes and seconds (P[n]Y[n]M[n]DT[n]H[n]M[n]S), e.g. P1D, P7D, PT12H or PT0.5S. Only the seconds can carry a fraction, to six places. Weeks are not supported: write P7D for P1W. Must be greater than zero, with no negative component. Evaluated in UTC, so P1D is exactly 24 hours. | [default to String]
**offset** | **String** | How the interval should be applied to the reference side value. Defaults to Either. Available values: Earlier, Later, Either. | [optional] [default to String]
**toleranceType** | **String** | Polymorphic discriminator. Supported types: CoreStringCross, CoreAttributeOptionality, CoreDateTolerance, Numeric, CoreMatchingSet. Available values: CoreStringCross, CoreAttributeOptionality, CoreDateTolerance, Numeric, CoreMatchingSet. | [default to String]
**ruleName** | **String** | The reference name of the rule that this tolerance relaxes. | [default to String]

```java
import com.finbourne.lusid.model.CoreDateTolerance;
import java.util.*;
import java.lang.System;
import java.net.URI;

String ReferenceSide = "example ReferenceSide";
String Interval = "example Interval";
@jakarta.annotation.Nullable String Offset = "example Offset";
String ToleranceType = "example ToleranceType";
String RuleName = "example RuleName";


CoreDateTolerance coreDateToleranceInstance = new CoreDateTolerance()
    .ReferenceSide(ReferenceSide)
    .Interval(Interval)
    .Offset(Offset)
    .ToleranceType(ToleranceType)
    .RuleName(RuleName);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
