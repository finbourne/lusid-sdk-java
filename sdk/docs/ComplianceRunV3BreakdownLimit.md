# com.finbourne.lusid.model.ComplianceRunV3BreakdownLimit
One threshold on one side of a V3 compliance rule's check, and whether a value is within it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**level** | **String** | Available values: HardFailure, SoftFailure, HardWarning, SoftWarning. | [optional] [default to String]
**side** | **String** | Available values: Upper, Lower. | [optional] [default to String]
**value** | **java.math.BigDecimal** |  | [optional] [default to java.math.BigDecimal]
**inclusive** | **Boolean** |  | [optional] [default to Boolean]
**source** | **String** |  | [optional] [default to String]
**withinLimit** | **Boolean** |  | [optional] [default to Boolean]

```java
import com.finbourne.lusid.model.ComplianceRunV3BreakdownLimit;
import java.util.*;
import java.lang.System;
import java.net.URI;

@jakarta.annotation.Nullable String Level = "example Level";
@jakarta.annotation.Nullable String Side = "example Side";
@jakarta.annotation.Nullable java.math.BigDecimal Value = new java.math.BigDecimal("100.00");
Boolean Inclusive = true;
@jakarta.annotation.Nullable String Source = "example Source";
@jakarta.annotation.Nullable Boolean WithinLimit = true;


ComplianceRunV3BreakdownLimit complianceRunV3BreakdownLimitInstance = new ComplianceRunV3BreakdownLimit()
    .Level(Level)
    .Side(Side)
    .Value(Value)
    .Inclusive(Inclusive)
    .Source(Source)
    .WithinLimit(WithinLimit);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
