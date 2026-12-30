# com.finbourne.lusid.model.InflationIndexationEvent
The day-on-day change in the indexed face of an inflation-linked bond, as its inflation index ratio moves  from one day to the next. A memo event: downstream it books a transaction whose units carry the day's indexed-face  change (the principal uplift) and whose cash is zero; nothing moves.  Mandatory participation.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**currency** | **String** | The bond&#39;s domestic currency. | [default to String]
**eventDate** | [**OffsetDateTime**](OffsetDateTime.md) | The instant from which the new index ratio applies: the bond&#39;s local midnight on the indexation day. On an  event LUSID generates it is returned in UTC, and the event id names the bond&#39;s local calendar day. An  upserted event may give it with any offset; it is normalised to UTC when stored.  This is a required field, unless otherwise supplied via \&quot;EventDateStamps\&quot; in  the instrument event upsert request. | [optional] [default to OffsetDateTime]
**indexRatioAfter** | **java.math.BigDecimal** | The bond&#39;s un-floored inflation index ratio on the event date. | [default to java.math.BigDecimal]
**indexRatioBefore** | **java.math.BigDecimal** | The bond&#39;s un-floored inflation index ratio on the day before the event date. | [default to java.math.BigDecimal]
**indexedFaceChangePerUnit** | **java.math.BigDecimal** | The day&#39;s change in indexed face per unit: the un-indexed face per unit multiplied by  (index ratio after minus index ratio before). | [default to java.math.BigDecimal]
**settlementDate** | [**OffsetDateTime**](OffsetDateTime.md) | The date the indexation settles. LUSID sets it on the events it generates when the recipe&#39;s bond lookup pricer  reads the index ratio a number of business days after the valuation date  (InflationIndexRatioBusinessDayOffset): it is then the date whose ratio the event books. When not set, the  indexation settles on the event date. An upserted event may give it with any offset; it is normalised to UTC  when stored. | [optional] [default to OffsetDateTime]
**fxRateDate** | [**OffsetDateTime**](OffsetDateTime.md) | The date whose FX quotes the rates of the transaction the event books are looked up at. LUSID sets it on the  events it generates when the recipe&#39;s bond lookup pricer reads the index ratio a number of business days after  the valuation date (InflationIndexRatioBusinessDayOffset): it is then the event date moved back that number of  business days on the bond&#39;s payment calendar. When not set, the rates are looked up at the event date. An  upserted event may give it with any offset, on or before the event date; it is normalised to UTC when stored. | [optional] [default to OffsetDateTime]

```java
import com.finbourne.lusid.model.InflationIndexationEvent;
import java.util.*;
import java.lang.System;
import java.net.URI;

String Currency = "example Currency";
OffsetDateTime EventDate = OffsetDateTime.now();
java.math.BigDecimal IndexRatioAfter = new java.math.BigDecimal("100.00");
java.math.BigDecimal IndexRatioBefore = new java.math.BigDecimal("100.00");
java.math.BigDecimal IndexedFaceChangePerUnit = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable OffsetDateTime SettlementDate = OffsetDateTime.now();
@jakarta.annotation.Nullable OffsetDateTime FxRateDate = OffsetDateTime.now();


InflationIndexationEvent inflationIndexationEventInstance = new InflationIndexationEvent()
    .Currency(Currency)
    .EventDate(EventDate)
    .IndexRatioAfter(IndexRatioAfter)
    .IndexRatioBefore(IndexRatioBefore)
    .IndexedFaceChangePerUnit(IndexedFaceChangePerUnit)
    .SettlementDate(SettlementDate)
    .FxRateDate(FxRateDate);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
