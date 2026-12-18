# com.finbourne.lusid.model.ComplianceRunV3BreakdownAdvancedFilterGroup
One group of a V3 compliance rule's advanced filter, its figure, and whether its items were kept.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**group** | **Map&lt;String, String&gt;** |  | [optional] [default to Map<String, String>]
**value** | **java.math.BigDecimal** |  | [optional] [default to java.math.BigDecimal]
**limits** | [**List&lt;ComplianceRunV3BreakdownLimit&gt;**](ComplianceRunV3BreakdownLimit.md) |  | [optional] [default to List<ComplianceRunV3BreakdownLimit>]
**kept** | **Boolean** |  | [optional] [default to Boolean]
**description** | **String** |  | [optional] [default to String]

```java
import com.finbourne.lusid.model.ComplianceRunV3BreakdownAdvancedFilterGroup;
import java.util.*;
import java.lang.System;
import java.net.URI;

@jakarta.annotation.Nullable Map<String, String> Group = new Map<String, String>();
@jakarta.annotation.Nullable java.math.BigDecimal Value = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable List<ComplianceRunV3BreakdownLimit> Limits = new List<ComplianceRunV3BreakdownLimit>();
Boolean Kept = true;
@jakarta.annotation.Nullable String Description = "example Description";


ComplianceRunV3BreakdownAdvancedFilterGroup complianceRunV3BreakdownAdvancedFilterGroupInstance = new ComplianceRunV3BreakdownAdvancedFilterGroup()
    .Group(Group)
    .Value(Value)
    .Limits(Limits)
    .Kept(Kept)
    .Description(Description);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
