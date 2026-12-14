# com.finbourne.lusid.model.BuiltCurveReadOptions
Conventions for the zero rate and forward rate read off a rates curve. They do not change the curve.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**compounding** | **String** | The compounding of the zero rate. Optional and, if omitted, Continuous.     Supported string (enumeration) values are: [Continuous, Annual, SemiAnnual]. | [optional] [default to String]
**forwardPeriod** | **String** | The period of the forward rate, as a tenor, for example \&quot;6M\&quot;. Optional and, if omitted, 3M. | [optional] [default to String]
**dayCount** | **String** | The day count convention that turns dates into times for the zero rate and forward rate, for example  Act365F. Optional and, if omitted, the curve&#39;s own. | [optional] [default to String]

```java
import com.finbourne.lusid.model.BuiltCurveReadOptions;
import java.util.*;
import java.lang.System;
import java.net.URI;

@jakarta.annotation.Nullable String Compounding = "example Compounding";
@jakarta.annotation.Nullable String ForwardPeriod = "example ForwardPeriod";
@jakarta.annotation.Nullable String DayCount = "example DayCount";


BuiltCurveReadOptions builtCurveReadOptionsInstance = new BuiltCurveReadOptions()
    .Compounding(Compounding)
    .ForwardPeriod(ForwardPeriod)
    .DayCount(DayCount);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
