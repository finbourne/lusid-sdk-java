# com.finbourne.lusid.model.SettlementInstructionRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**settlementInstructionId** | **String** |  | [default to String]
**transactionId** | **String** |  | [default to String]
**settlementCategory** | **String** | Available values: StockSettlement, CashSettlement, DeferredCashReceipt. | [default to String]
**instructionType** | **String** | Available values: Complete, CancelAutomatic, Partial. | [optional] [default to String]
**instrumentIdentifiers** | **Map&lt;String, String&gt;** |  | [default to Map<String, String>]
**contractualSettlementDate** | [**OffsetDateTime**](OffsetDateTime.md) |  | [optional] [default to OffsetDateTime]
**actualSettlementDate** | [**OffsetDateTime**](OffsetDateTime.md) |  | [default to OffsetDateTime]
**units** | **java.math.BigDecimal** |  | [default to java.math.BigDecimal]
**subHoldingKeyOverrides** | [**Map&lt;String, PerpetualProperty&gt;**](PerpetualProperty.md) |  | [optional] [default to Map<String, PerpetualProperty>]
**custodianAccountOverride** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**instructionToPortfolioRate** | **java.math.BigDecimal** |  | [optional] [default to java.math.BigDecimal]
**settlementInLieu** | [**SettlementInLieu**](SettlementInLieu.md) |  | [optional] [default to SettlementInLieu]
**properties** | [**List&lt;PerpetualProperty&gt;**](PerpetualProperty.md) |  | [optional] [default to List<PerpetualProperty>]
**applyTolerance** | **Boolean** |  | [optional] [default to Boolean]

```java
import com.finbourne.lusid.model.SettlementInstructionRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

String SettlementInstructionId = "example SettlementInstructionId";
String TransactionId = "example TransactionId";
String SettlementCategory = "example SettlementCategory";
@jakarta.annotation.Nullable String InstructionType = "example InstructionType";
Map<String, String> InstrumentIdentifiers = new Map<String, String>();
@jakarta.annotation.Nullable OffsetDateTime ContractualSettlementDate = OffsetDateTime.now();
OffsetDateTime ActualSettlementDate = OffsetDateTime.now();
java.math.BigDecimal Units = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable Map<String, PerpetualProperty> SubHoldingKeyOverrides = new Map<String, PerpetualProperty>();
ResourceId CustodianAccountOverride = new ResourceId();
@jakarta.annotation.Nullable java.math.BigDecimal InstructionToPortfolioRate = new java.math.BigDecimal("100.00");
SettlementInLieu SettlementInLieu = new SettlementInLieu();
@jakarta.annotation.Nullable List<PerpetualProperty> Properties = new List<PerpetualProperty>();
@jakarta.annotation.Nullable Boolean ApplyTolerance = true;


SettlementInstructionRequest settlementInstructionRequestInstance = new SettlementInstructionRequest()
    .SettlementInstructionId(SettlementInstructionId)
    .TransactionId(TransactionId)
    .SettlementCategory(SettlementCategory)
    .InstructionType(InstructionType)
    .InstrumentIdentifiers(InstrumentIdentifiers)
    .ContractualSettlementDate(ContractualSettlementDate)
    .ActualSettlementDate(ActualSettlementDate)
    .Units(Units)
    .SubHoldingKeyOverrides(SubHoldingKeyOverrides)
    .CustodianAccountOverride(CustodianAccountOverride)
    .InstructionToPortfolioRate(InstructionToPortfolioRate)
    .SettlementInLieu(SettlementInLieu)
    .Properties(Properties)
    .ApplyTolerance(ApplyTolerance);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
