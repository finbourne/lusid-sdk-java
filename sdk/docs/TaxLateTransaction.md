# com.finbourne.lusid.model.TaxLateTransaction

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**portfolio** | [**ResourceId**](ResourceId.md) |  | [default to ResourceId]
**transactionId** | **String** | The identifier of the transaction. | [default to String]
**changeType** | **String** | What was done to the transaction. Available values: TransactionAdded, TransactionAmended, TransactionCancelled. | [default to String]
**instrumentId** | **String** | The LUSID unique identifier of the transaction&#39;s instrument. | [default to String]
**instrumentName** | **String** | The name of the transaction&#39;s instrument. | [optional] [default to String]
**transactionType** | **String** | The type of the transaction. | [default to String]
**tradeDate** | [**OffsetDateTime**](OffsetDateTime.md) | The trade date of the transaction. | [default to OffsetDateTime]
**settlementDate** | [**OffsetDateTime**](OffsetDateTime.md) | The settlement date of the transaction. | [default to OffsetDateTime]
**enteredAt** | [**OffsetDateTime**](OffsetDateTime.md) | The asAt the change was made at. Absent where the records do not carry it. | [optional] [default to OffsetDateTime]
**userId** | **String** | The user who made the change. Absent where the records do not carry it. | [optional] [default to String]
**inPeriod** | **Boolean** | Whether the trade date is inside the tax period. A transaction dated before the period is listed as well, because it changes what the period opens with. | [default to Boolean]

```java
import com.finbourne.lusid.model.TaxLateTransaction;
import java.util.*;
import java.lang.System;
import java.net.URI;

ResourceId Portfolio = new ResourceId();
String TransactionId = "example TransactionId";
String ChangeType = "example ChangeType";
String InstrumentId = "example InstrumentId";
@jakarta.annotation.Nullable String InstrumentName = "example InstrumentName";
String TransactionType = "example TransactionType";
OffsetDateTime TradeDate = OffsetDateTime.now();
OffsetDateTime SettlementDate = OffsetDateTime.now();
@jakarta.annotation.Nullable OffsetDateTime EnteredAt = OffsetDateTime.now();
@jakarta.annotation.Nullable String UserId = "example UserId";
Boolean InPeriod = true;


TaxLateTransaction taxLateTransactionInstance = new TaxLateTransaction()
    .Portfolio(Portfolio)
    .TransactionId(TransactionId)
    .ChangeType(ChangeType)
    .InstrumentId(InstrumentId)
    .InstrumentName(InstrumentName)
    .TransactionType(TransactionType)
    .TradeDate(TradeDate)
    .SettlementDate(SettlementDate)
    .EnteredAt(EnteredAt)
    .UserId(UserId)
    .InPeriod(InPeriod);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
