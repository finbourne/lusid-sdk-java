# com.finbourne.lusid.model.TaxTakeOnLoadedRecord
One record of a chargeable gains take-on as it was loaded: a tax lot, or an addition to a 1982 holding.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**recordId** | **String** | The identifier of the loaded record, unique within a response. | [optional] [default to String]
**recordType** | **String** | LoadedTaxLot for a tax lot of the take-on, LoadedAddition for an addition to a 1982 holding. | [optional] [default to String]
**fundId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**portfolioId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**instrumentId** | **String** | The LUSID unique identifier of the instrument. Absent on a fund-level row. | [optional] [default to String]
**poolRole** | **String** | The chargeable gains role of the pool record: Section104Pool, Holding1982 or Holding1965. Absent on a holding-level row. | [optional] [default to String]
**loadedEffectiveAt** | [**OffsetDateTime**](OffsetDateTime.md) | The effective datetime the record was loaded at. | [optional] [default to OffsetDateTime]
**loadedAsAt** | [**OffsetDateTime**](OffsetDateTime.md) | The asAt the record was loaded at. | [optional] [default to OffsetDateTime]
**date** | [**OffsetDateTime**](OffsetDateTime.md) | The purchase date of a loaded lot, or the date of an addition. | [optional] [default to OffsetDateTime]
**units** | **java.math.BigDecimal** | The units of a loaded lot. Absent on an addition. | [optional] [default to java.math.BigDecimal]
**cost** | **java.math.BigDecimal** | The cost of a loaded lot in the portfolio&#39;s base currency, or the cost of an addition. | [optional] [default to java.math.BigDecimal]
**indexation** | **java.math.BigDecimal** | The indexation allowance loaded with the record. Absent when none was loaded. | [optional] [default to java.math.BigDecimal]
**indexedTo** | [**OffsetDateTime**](OffsetDateTime.md) | The date the loaded indexation runs to. Absent when none was loaded. | [optional] [default to OffsetDateTime]
**originalCost** | **java.math.BigDecimal** | The original cost of a 1982 or 1965 holding. Absent when none was loaded. | [optional] [default to java.math.BigDecimal]
**marketValue1982** | **java.math.BigDecimal** | The 31 March 1982 market value of a 1982 or 1965 holding. Absent when none was loaded. | [optional] [default to java.math.BigDecimal]
**rebasingElection** | **Boolean** | Whether a rebasing election was loaded with the record. Absent when none was loaded. | [optional] [default to Boolean]
**paidCost** | **java.math.BigDecimal** | The cost paid for an addition, where it differs from its cost. Absent when none was loaded. | [optional] [default to java.math.BigDecimal]

```java
import com.finbourne.lusid.model.TaxTakeOnLoadedRecord;
import java.util.*;
import java.lang.System;
import java.net.URI;

@jakarta.annotation.Nullable String RecordId = "example RecordId";
@jakarta.annotation.Nullable String RecordType = "example RecordType";
ResourceId FundId = new ResourceId();
ResourceId PortfolioId = new ResourceId();
@jakarta.annotation.Nullable String InstrumentId = "example InstrumentId";
@jakarta.annotation.Nullable String PoolRole = "example PoolRole";
OffsetDateTime LoadedEffectiveAt = OffsetDateTime.now();
OffsetDateTime LoadedAsAt = OffsetDateTime.now();
@jakarta.annotation.Nullable OffsetDateTime Date = OffsetDateTime.now();
@jakarta.annotation.Nullable java.math.BigDecimal Units = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable java.math.BigDecimal Cost = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable java.math.BigDecimal Indexation = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable OffsetDateTime IndexedTo = OffsetDateTime.now();
@jakarta.annotation.Nullable java.math.BigDecimal OriginalCost = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable java.math.BigDecimal MarketValue1982 = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable Boolean RebasingElection = true;
@jakarta.annotation.Nullable java.math.BigDecimal PaidCost = new java.math.BigDecimal("100.00");


TaxTakeOnLoadedRecord taxTakeOnLoadedRecordInstance = new TaxTakeOnLoadedRecord()
    .RecordId(RecordId)
    .RecordType(RecordType)
    .FundId(FundId)
    .PortfolioId(PortfolioId)
    .InstrumentId(InstrumentId)
    .PoolRole(PoolRole)
    .LoadedEffectiveAt(LoadedEffectiveAt)
    .LoadedAsAt(LoadedAsAt)
    .Date(Date)
    .Units(Units)
    .Cost(Cost)
    .Indexation(Indexation)
    .IndexedTo(IndexedTo)
    .OriginalCost(OriginalCost)
    .MarketValue1982(MarketValue1982)
    .RebasingElection(RebasingElection)
    .PaidCost(PaidCost);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
