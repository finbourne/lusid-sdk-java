# com.finbourne.lusid.model.TaxTakeOnCheckResponse
One check of a take-on reconciliation with the records behind each of its sides.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**checkId** | **String** | The identifier of the check, stable across reads of the same take-on. Pass it to GetTaxTakeOnReconciliationCheck to see the records behind the row. | [optional] [default to String]
**checkCode** | **String** | The kind of check: HoldingPosition, NominalRollForward, PoolUnits, PoolRecordUnits, PoolRecordCost, PoolRecordIndexedCost, PoolRecordIndexedTo, Holding1982OriginalCost, Holding1982MarketValue, AdditionCost or AdditionIndexation. BroughtForwardVintage, BroughtForwardLosses and LoanRelationshipCarryingValue are reserved for checks against the prior return and are not produced yet. | [optional] [default to String]
**level** | **String** | What the row compares: Holding, Pool, PoolRecord or Addition. Fund is reserved for a figure of the fund as a whole and is not produced yet. | [optional] [default to String]
**fundId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**portfolioId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**instrumentId** | **String** | The LUSID unique identifier of the instrument. Absent on a fund-level row. | [optional] [default to String]
**poolRole** | **String** | The chargeable gains role of the pool record: Section104Pool, Holding1982 or Holding1965. Absent on a holding-level row. | [optional] [default to String]
**recordId** | **String** | The identifier of the record within the holding, for example the date of a 1982 holding addition. Absent when the row covers the whole holding or pool record. | [optional] [default to String]
**comparedAt** | [**OffsetDateTime**](OffsetDateTime.md) | The effective datetime the two sides are compared at: the datetime the take-on was loaded at, or the take-on date for a check that rolls the loaded position forward. | [optional] [default to OffsetDateTime]
**expected** | **java.math.BigDecimal** | The figure from the take-on as loaded. A cost or an indexed cost is the sum of the loaded lots with each lot rounded to the base currency of its portfolio as the take-on booked it. Absent on a check that compares dates. | [optional] [default to java.math.BigDecimal]
**actual** | **java.math.BigDecimal** | The figure LUSID holds. Absent on a check that compares dates. | [optional] [default to java.math.BigDecimal]
**difference** | **java.math.BigDecimal** | Actual less expected. Absent on a check that compares dates. | [optional] [default to java.math.BigDecimal]
**tolerance** | **java.math.BigDecimal** | The largest absolute difference that still passes: zero for units, 0.005 for amounts so that they agree to the penny. | [optional] [default to java.math.BigDecimal]
**expectedDate** | [**OffsetDateTime**](OffsetDateTime.md) | The date from the take-on as loaded, on a check that compares dates. | [optional] [default to OffsetDateTime]
**actualDate** | [**OffsetDateTime**](OffsetDateTime.md) | The date LUSID holds, on a check that compares dates. | [optional] [default to OffsetDateTime]
**status** | **String** | Pass, Fail or NotApplicable. | [optional] [default to String]
**message** | **String** | A description of what was compared and, on a failing check, of the break. | [optional] [default to String]
**expectedRecords** | [**List&lt;TaxTakeOnCheckRecordRow&gt;**](TaxTakeOnCheckRecordRow.md) | The records of the take-on as loaded that make up the expected figure. | [optional] [default to List<TaxTakeOnCheckRecordRow>]
**actualRecords** | [**List&lt;TaxTakeOnCheckRecordRow&gt;**](TaxTakeOnCheckRecordRow.md) | The LUSID records that make up the actual figure. | [optional] [default to List<TaxTakeOnCheckRecordRow>]

```java
import com.finbourne.lusid.model.TaxTakeOnCheckResponse;
import java.util.*;
import java.lang.System;
import java.net.URI;

@jakarta.annotation.Nullable String CheckId = "example CheckId";
@jakarta.annotation.Nullable String CheckCode = "example CheckCode";
@jakarta.annotation.Nullable String Level = "example Level";
ResourceId FundId = new ResourceId();
ResourceId PortfolioId = new ResourceId();
@jakarta.annotation.Nullable String InstrumentId = "example InstrumentId";
@jakarta.annotation.Nullable String PoolRole = "example PoolRole";
@jakarta.annotation.Nullable String RecordId = "example RecordId";
OffsetDateTime ComparedAt = OffsetDateTime.now();
@jakarta.annotation.Nullable java.math.BigDecimal Expected = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable java.math.BigDecimal Actual = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable java.math.BigDecimal Difference = new java.math.BigDecimal("100.00");
java.math.BigDecimal Tolerance = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable OffsetDateTime ExpectedDate = OffsetDateTime.now();
@jakarta.annotation.Nullable OffsetDateTime ActualDate = OffsetDateTime.now();
@jakarta.annotation.Nullable String Status = "example Status";
@jakarta.annotation.Nullable String Message = "example Message";
@jakarta.annotation.Nullable List<TaxTakeOnCheckRecordRow> ExpectedRecords = new List<TaxTakeOnCheckRecordRow>();
@jakarta.annotation.Nullable List<TaxTakeOnCheckRecordRow> ActualRecords = new List<TaxTakeOnCheckRecordRow>();


TaxTakeOnCheckResponse taxTakeOnCheckResponseInstance = new TaxTakeOnCheckResponse()
    .CheckId(CheckId)
    .CheckCode(CheckCode)
    .Level(Level)
    .FundId(FundId)
    .PortfolioId(PortfolioId)
    .InstrumentId(InstrumentId)
    .PoolRole(PoolRole)
    .RecordId(RecordId)
    .ComparedAt(ComparedAt)
    .Expected(Expected)
    .Actual(Actual)
    .Difference(Difference)
    .Tolerance(Tolerance)
    .ExpectedDate(ExpectedDate)
    .ActualDate(ActualDate)
    .Status(Status)
    .Message(Message)
    .ExpectedRecords(ExpectedRecords)
    .ActualRecords(ActualRecords);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
