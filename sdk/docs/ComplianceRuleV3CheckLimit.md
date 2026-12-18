# com.finbourne.lusid.model.ComplianceRuleV3CheckLimit
A limit the measured value must not pass: its value, whether a value landing exactly on it satisfies it, and an  optional property to read the value from.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**value** | **java.math.BigDecimal** |  | [default to java.math.BigDecimal]
**inclusive** | **Boolean** |  | [default to Boolean]
**property** | **String** |  | [optional] [default to String]

```java
import com.finbourne.lusid.model.ComplianceRuleV3CheckLimit;
import java.util.*;
import java.lang.System;
import java.net.URI;

java.math.BigDecimal Value = new java.math.BigDecimal("100.00");
Boolean Inclusive = true;
@jakarta.annotation.Nullable String Property = "example Property";


ComplianceRuleV3CheckLimit complianceRuleV3CheckLimitInstance = new ComplianceRuleV3CheckLimit()
    .Value(Value)
    .Inclusive(Inclusive)
    .Property(Property);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
