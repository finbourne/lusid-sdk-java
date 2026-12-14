# com.finbourne.lusid.model.BuiltCurvePoint
The values of a built curve at one date.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date** | [**OffsetDateTime**](OffsetDateTime.md) | The date of the point. | [optional] [default to OffsetDateTime]
**tenor** | **String** | The tenor from the curve&#39;s base date, when the point was asked for as a tenor. | [optional] [default to String]
**isNode** | **Boolean** | True for one of the curve&#39;s own nodes: the date of one of the inputs it was built from.  False for a point that was asked for. | [optional] [default to Boolean]
**values** | **Map&lt;String, java.math.BigDecimal&gt;** | The values at the point, by name. Which names are present depends on the curve family.  Absent when the point could not be read. | [optional] [default to Map<String, java.math.BigDecimal>]
**failure** | **String** | Why the point could not be read, for example a point beyond the last node of a curve whose extrapolation  is None. The other points are unaffected. | [optional] [default to String]

```java
import com.finbourne.lusid.model.BuiltCurvePoint;
import java.util.*;
import java.lang.System;
import java.net.URI;

OffsetDateTime Date = OffsetDateTime.now();
@jakarta.annotation.Nullable String Tenor = "example Tenor";
Boolean IsNode = true;
@jakarta.annotation.Nullable Map<String, java.math.BigDecimal> Values = new Map<String, java.math.BigDecimal>();
@jakarta.annotation.Nullable String Failure = "example Failure";


BuiltCurvePoint builtCurvePointInstance = new BuiltCurvePoint()
    .Date(Date)
    .Tenor(Tenor)
    .IsNode(IsNode)
    .Values(Values)
    .Failure(Failure);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
