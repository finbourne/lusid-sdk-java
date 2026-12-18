# com.finbourne.lusid.model.TaxTakeOnCheckRecordRow
One record behind a side of a take-on reconciliation check.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**side** | **String** | Expected for a record of the take-on as loaded, Actual for a LUSID record. | [optional] [default to String]
**recordType** | **String** | The kind of record: LoadedTaxLot, LoadedAddition, Transaction, TaxLot, Addition or Holding. | [optional] [default to String]
**recordId** | **String** | The identifier of the record: a loaded lot or addition, a transaction id or a tax lot id. | [optional] [default to String]
**fundId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**portfolioId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**instrumentId** | **String** | The LUSID unique identifier of the instrument. Absent on a fund-level row. | [optional] [default to String]
**poolRole** | **String** | The chargeable gains role of the pool record: Section104Pool, Holding1982 or Holding1965. Absent on a holding-level row. | [optional] [default to String]
**date** | [**OffsetDateTime**](OffsetDateTime.md) | The date of the record: the purchase date of a lot, the date of an addition or the date of a transaction. | [optional] [default to OffsetDateTime]
**units** | **java.math.BigDecimal** | The units of the record, where it carries units. | [optional] [default to java.math.BigDecimal]
**amount** | **java.math.BigDecimal** | The amount of the record in the figure the check compares, where it carries one. | [optional] [default to java.math.BigDecimal]

```java
import com.finbourne.lusid.model.TaxTakeOnCheckRecordRow;
import java.util.*;
import java.lang.System;
import java.net.URI;

@jakarta.annotation.Nullable String Side = "example Side";
@jakarta.annotation.Nullable String RecordType = "example RecordType";
@jakarta.annotation.Nullable String RecordId = "example RecordId";
ResourceId FundId = new ResourceId();
ResourceId PortfolioId = new ResourceId();
@jakarta.annotation.Nullable String InstrumentId = "example InstrumentId";
@jakarta.annotation.Nullable String PoolRole = "example PoolRole";
@jakarta.annotation.Nullable OffsetDateTime Date = OffsetDateTime.now();
@jakarta.annotation.Nullable java.math.BigDecimal Units = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable java.math.BigDecimal Amount = new java.math.BigDecimal("100.00");


TaxTakeOnCheckRecordRow taxTakeOnCheckRecordRowInstance = new TaxTakeOnCheckRecordRow()
    .Side(Side)
    .RecordType(RecordType)
    .RecordId(RecordId)
    .FundId(FundId)
    .PortfolioId(PortfolioId)
    .InstrumentId(InstrumentId)
    .PoolRole(PoolRole)
    .Date(Date)
    .Units(Units)
    .Amount(Amount);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
