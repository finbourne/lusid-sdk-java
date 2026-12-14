# com.finbourne.lusid.model.BuiltCurveInputDiagnostic
How well a built curve reproduces one of the instruments it was built from.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**input** | **String** | The input instrument, by type and maturity. | [optional] [default to String]
**maturity** | [**OffsetDateTime**](OffsetDateTime.md) | The maturity of the input instrument. | [optional] [default to OffsetDateTime]
**quote** | **java.math.BigDecimal** | The quote given for the instrument. | [optional] [default to java.math.BigDecimal]
**builtValue** | **java.math.BigDecimal** | The value the built curve gives the instrument, on the same terms as the quote. | [optional] [default to java.math.BigDecimal]
**difference** | **java.math.BigDecimal** | The built value less the quote. | [optional] [default to java.math.BigDecimal]

```java
import com.finbourne.lusid.model.BuiltCurveInputDiagnostic;
import java.util.*;
import java.lang.System;
import java.net.URI;

@jakarta.annotation.Nullable String Input = "example Input";
OffsetDateTime Maturity = OffsetDateTime.now();
java.math.BigDecimal Quote = new java.math.BigDecimal("100.00");
java.math.BigDecimal BuiltValue = new java.math.BigDecimal("100.00");
java.math.BigDecimal Difference = new java.math.BigDecimal("100.00");


BuiltCurveInputDiagnostic builtCurveInputDiagnosticInstance = new BuiltCurveInputDiagnostic()
    .Input(Input)
    .Maturity(Maturity)
    .Quote(Quote)
    .BuiltValue(BuiltValue)
    .Difference(Difference);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
