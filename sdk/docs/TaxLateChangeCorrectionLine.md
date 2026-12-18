# com.finbourne.lusid.model.TaxLateChangeCorrectionLine

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**transactionId** | **String** | The identifier of the transaction, or other source, the lines were posted for. | [default to String]
**journalEntryAction** | **String** | Whether the lines reverse what the ledger held or post it again. Available values: Reversal, TrueUp. | [default to String]
**accountingDate** | [**OffsetDateTime**](OffsetDateTime.md) | The earliest date the lines are accounted for on. | [default to OffsetDateTime]
**activityDate** | [**OffsetDateTime**](OffsetDateTime.md) | The earliest date of the activity the lines correct. | [default to OffsetDateTime]
**instrumentId** | **String** | The LUSID unique identifier of the lines&#39; instrument: the security&#39;s, where the lines are on a security and on the cash it settles in. | [optional] [default to String]
**economicBucket** | **String** | The economic bucket of the lines. | [default to String]
**baseAmount** | **java.math.BigDecimal** | The sum of the lines in the base currency of the Fund, signed as the ledger signs them: a debit is positive. | [default to java.math.BigDecimal]

```java
import com.finbourne.lusid.model.TaxLateChangeCorrectionLine;
import java.util.*;
import java.lang.System;
import java.net.URI;

String TransactionId = "example TransactionId";
String JournalEntryAction = "example JournalEntryAction";
OffsetDateTime AccountingDate = OffsetDateTime.now();
OffsetDateTime ActivityDate = OffsetDateTime.now();
@jakarta.annotation.Nullable String InstrumentId = "example InstrumentId";
String EconomicBucket = "example EconomicBucket";
java.math.BigDecimal BaseAmount = new java.math.BigDecimal("100.00");


TaxLateChangeCorrectionLine taxLateChangeCorrectionLineInstance = new TaxLateChangeCorrectionLine()
    .TransactionId(TransactionId)
    .JournalEntryAction(JournalEntryAction)
    .AccountingDate(AccountingDate)
    .ActivityDate(ActivityDate)
    .InstrumentId(InstrumentId)
    .EconomicBucket(EconomicBucket)
    .BaseAmount(BaseAmount);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
