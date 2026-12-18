# com.finbourne.lusid.model.ComplianceRunV3BreakdownGroup
One group of a V3 compliance rule breakdown, its figures, its limits and its items.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**groupKey** | **String** |  | [optional] [default to String]
**group** | **Map&lt;String, String&gt;** |  | [optional] [default to Map<String, String>]
**outcome** | **String** | Available values: Success, Warning, Failure, MissingData, Errored. | [optional] [default to String]
**description** | **String** |  | [optional] [default to String]
**value** | **java.math.BigDecimal** |  | [optional] [default to java.math.BigDecimal]
**numerator** | **java.math.BigDecimal** |  | [optional] [default to java.math.BigDecimal]
**denominator** | **java.math.BigDecimal** |  | [optional] [default to java.math.BigDecimal]
**limits** | [**List&lt;ComplianceRunV3BreakdownLimit&gt;**](ComplianceRunV3BreakdownLimit.md) |  | [optional] [default to List<ComplianceRunV3BreakdownLimit>]
**missingData** | **List&lt;String&gt;** |  | [optional] [default to List<String>]
**items** | [**List&lt;ComplianceRunV3BreakdownItem&gt;**](ComplianceRunV3BreakdownItem.md) |  | [optional] [default to List<ComplianceRunV3BreakdownItem>]

```java
import com.finbourne.lusid.model.ComplianceRunV3BreakdownGroup;
import java.util.*;
import java.lang.System;
import java.net.URI;

@jakarta.annotation.Nullable String GroupKey = "example GroupKey";
@jakarta.annotation.Nullable Map<String, String> Group = new Map<String, String>();
@jakarta.annotation.Nullable String Outcome = "example Outcome";
@jakarta.annotation.Nullable String Description = "example Description";
@jakarta.annotation.Nullable java.math.BigDecimal Value = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable java.math.BigDecimal Numerator = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable java.math.BigDecimal Denominator = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable List<ComplianceRunV3BreakdownLimit> Limits = new List<ComplianceRunV3BreakdownLimit>();
@jakarta.annotation.Nullable List<String> MissingData = new List<String>();
@jakarta.annotation.Nullable List<ComplianceRunV3BreakdownItem> Items = new List<ComplianceRunV3BreakdownItem>();


ComplianceRunV3BreakdownGroup complianceRunV3BreakdownGroupInstance = new ComplianceRunV3BreakdownGroup()
    .GroupKey(GroupKey)
    .Group(Group)
    .Outcome(Outcome)
    .Description(Description)
    .Value(Value)
    .Numerator(Numerator)
    .Denominator(Denominator)
    .Limits(Limits)
    .MissingData(MissingData)
    .Items(Items);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
