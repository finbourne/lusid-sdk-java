# com.finbourne.lusid.model.ValuationPointSettlementActivity

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**journalEntryAction** | **String** | Default for activity settled in the period. Reversal and TrueUp for the correction of activity dated in a period accepted before it: what was reported and is no longer so, and what replaced it. Available values: Default, Reversal, TrueUp. | [default to String]
**accountingDate** | [**OffsetDateTime**](OffsetDateTime.md) | The activity date of a Default row. The start of the period a Reversal or TrueUp row is reported in. | [default to OffsetDateTime]
**originalValuationPointCode** | **String** | The valuation point whose period contains the activity date of a Reversal or TrueUp row. Not populated for a Default row. | [optional] [default to String]
**correctionReason** | **String** | Why a Reversal or TrueUp row is reported: TransactionBackdated, TransactionAmended, TransactionCancelled, InstructionAdded, InstructionAmended, InstructionCancelled, InstructionRejected, AutomaticCancelled, EventAdded, EventAmended, EventCancelled or EntitlementChanged. EventAdded is an event that did not exist when the period was accepted, and EventAmended one that did and has changed since. Not populated for a Default row. Available values: TransactionBackdated, TransactionAmended, TransactionCancelled, InstructionAdded, InstructionAmended, InstructionCancelled, InstructionRejected, AutomaticCancelled, EventAmended, EventCancelled, EntitlementChanged, EventAdded. | [optional] [default to String]
**settlementCurrency** | **String** | The ISO code of the currency the cash settled in. For a settlement in lieu this is the currency paid. | [optional] [default to String]
**portfolioId** | [**ResourceId**](ResourceId.md) |  | [default to ResourceId]
**settlementActivity** | [**SettlementActivity**](SettlementActivity.md) |  | [default to SettlementActivity]
**properties** | [**Map&lt;String, Property&gt;**](Property.md) | The requested properties of the instrument the activity settles, and of its portfolio. Not populated when none are asked for. | [optional] [default to Map<String, Property>]

```java
import com.finbourne.lusid.model.ValuationPointSettlementActivity;
import java.util.*;
import java.lang.System;
import java.net.URI;

String JournalEntryAction = "example JournalEntryAction";
OffsetDateTime AccountingDate = OffsetDateTime.now();
@jakarta.annotation.Nullable String OriginalValuationPointCode = "example OriginalValuationPointCode";
@jakarta.annotation.Nullable String CorrectionReason = "example CorrectionReason";
@jakarta.annotation.Nullable String SettlementCurrency = "example SettlementCurrency";
ResourceId PortfolioId = new ResourceId();
SettlementActivity SettlementActivity = new SettlementActivity();
@jakarta.annotation.Nullable Map<String, Property> Properties = new Map<String, Property>();


ValuationPointSettlementActivity valuationPointSettlementActivityInstance = new ValuationPointSettlementActivity()
    .JournalEntryAction(JournalEntryAction)
    .AccountingDate(AccountingDate)
    .OriginalValuationPointCode(OriginalValuationPointCode)
    .CorrectionReason(CorrectionReason)
    .SettlementCurrency(SettlementCurrency)
    .PortfolioId(PortfolioId)
    .SettlementActivity(SettlementActivity)
    .Properties(Properties);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
