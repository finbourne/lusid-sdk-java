# com.finbourne.lusid.model.ComplianceRunV3BreakdownItem
An item that went into a group of a V3 compliance rule breakdown.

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
**counted** | **Boolean** |  | [optional] [default to Boolean]
**notCountedBy** | **String** | Available values: MeasureFilter, MissingData, OtherLeg. | [optional] [default to String]
**contribution** | **java.math.BigDecimal** |  | [optional] [default to java.math.BigDecimal]
**shareOfGroup** | **java.math.BigDecimal** |  | [optional] [default to java.math.BigDecimal]
**shareOfDenominator** | **java.math.BigDecimal** |  | [optional] [default to java.math.BigDecimal]
**denominatorContribution** | **java.math.BigDecimal** |  | [optional] [default to java.math.BigDecimal]
**decisive** | **Boolean** |  | [optional] [default to Boolean]
**reason** | **String** |  | [optional] [default to String]

```java
import com.finbourne.lusid.model.ComplianceRunV3BreakdownItem;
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
Boolean Counted = true;
@jakarta.annotation.Nullable String NotCountedBy = "example NotCountedBy";
@jakarta.annotation.Nullable java.math.BigDecimal Contribution = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable java.math.BigDecimal ShareOfGroup = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable java.math.BigDecimal ShareOfDenominator = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable java.math.BigDecimal DenominatorContribution = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable Boolean Decisive = true;
@jakarta.annotation.Nullable String Reason = "example Reason";


ComplianceRunV3BreakdownItem complianceRunV3BreakdownItemInstance = new ComplianceRunV3BreakdownItem()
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
    .Counted(Counted)
    .NotCountedBy(NotCountedBy)
    .Contribution(Contribution)
    .ShareOfGroup(ShareOfGroup)
    .ShareOfDenominator(ShareOfDenominator)
    .DenominatorContribution(DenominatorContribution)
    .Decisive(Decisive)
    .Reason(Reason);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
