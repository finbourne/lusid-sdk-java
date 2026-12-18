# com.finbourne.lusid.model.ComplianceRunV3BreakdownExcludedItem
An item a V3 compliance rule saw but left out before grouping.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **String** | Available values: Holding, Order. | [optional] [default to String]
**instrumentId** | **String** |  | [optional] [default to String]
**holdingId** | **String** |  | [optional] [default to String]
**orderId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**holdingType** | **String** |  | [optional] [default to String]
**instrumentType** | **String** |  | [optional] [default to String]
**properties** | **Map&lt;String, Object&gt;** |  | [optional] [default to Map<String, Object>]
**pvInReportCcy** | **java.math.BigDecimal** |  | [optional] [default to java.math.BigDecimal]
**exposureInReportCcy** | **java.math.BigDecimal** |  | [optional] [default to java.math.BigDecimal]
**units** | **java.math.BigDecimal** |  | [optional] [default to java.math.BigDecimal]
**excludedBy** | **String** | Available values: Filter, AdvancedFilter, NoGroupValue, MissingData. | [optional] [default to String]
**reason** | **String** |  | [optional] [default to String]
**denominatorContribution** | **java.math.BigDecimal** |  | [optional] [default to java.math.BigDecimal]
**advancedFilterGroup** | [**ComplianceRunV3BreakdownAdvancedFilterGroup**](ComplianceRunV3BreakdownAdvancedFilterGroup.md) |  | [optional] [default to ComplianceRunV3BreakdownAdvancedFilterGroup]

```java
import com.finbourne.lusid.model.ComplianceRunV3BreakdownExcludedItem;
import java.util.*;
import java.lang.System;
import java.net.URI;

@jakarta.annotation.Nullable String Type = "example Type";
@jakarta.annotation.Nullable String InstrumentId = "example InstrumentId";
@jakarta.annotation.Nullable String HoldingId = "example HoldingId";
ResourceId OrderId = new ResourceId();
@jakarta.annotation.Nullable String HoldingType = "example HoldingType";
@jakarta.annotation.Nullable String InstrumentType = "example InstrumentType";
@jakarta.annotation.Nullable Map<String, Object> Properties = new Map<String, Object>();
@jakarta.annotation.Nullable java.math.BigDecimal PvInReportCcy = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable java.math.BigDecimal ExposureInReportCcy = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable java.math.BigDecimal Units = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable String ExcludedBy = "example ExcludedBy";
@jakarta.annotation.Nullable String Reason = "example Reason";
@jakarta.annotation.Nullable java.math.BigDecimal DenominatorContribution = new java.math.BigDecimal("100.00");
ComplianceRunV3BreakdownAdvancedFilterGroup AdvancedFilterGroup = new ComplianceRunV3BreakdownAdvancedFilterGroup();


ComplianceRunV3BreakdownExcludedItem complianceRunV3BreakdownExcludedItemInstance = new ComplianceRunV3BreakdownExcludedItem()
    .Type(Type)
    .InstrumentId(InstrumentId)
    .HoldingId(HoldingId)
    .OrderId(OrderId)
    .HoldingType(HoldingType)
    .InstrumentType(InstrumentType)
    .Properties(Properties)
    .PvInReportCcy(PvInReportCcy)
    .ExposureInReportCcy(ExposureInReportCcy)
    .Units(Units)
    .ExcludedBy(ExcludedBy)
    .Reason(Reason)
    .DenominatorContribution(DenominatorContribution)
    .AdvancedFilterGroup(AdvancedFilterGroup);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
