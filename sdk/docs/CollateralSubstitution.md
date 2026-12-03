# com.finbourne.lusid.model.CollateralSubstitution
A swap of collateral already posted for cheaper free collateral under one margin item: what to take back and what  to post in its place, with the daily cost before and after. Delivery never covers less than the recall. An item  the pass found no swap for is listed with the reason. Amounts are in the agreement's base currency.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**runId** | **String** | The run whose allocation pass made the substitution. Filterable. | [default to String]
**outcome** | **String** | What the pass found: Swapped, NoPostedCollateral, NoFreeInventory, NoCheaperCollateral or BelowMinimum. Filterable. | [default to String]
**inventorySource** | **String** | Where the holdings were read from: RunStore for the proposal the run made. | [default to String]
**asAt** | [**OffsetDateTime**](OffsetDateTime.md) | The asAt the holdings and terms were read at. | [default to OffsetDateTime]
**agreementId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**item** | **String** | The margin item the collateral is posted against. Filterable. | [optional] [default to String]
**counterparty** | [**CounterpartyIdentifier**](CounterpartyIdentifier.md) |  | [optional] [default to CounterpartyIdentifier]
**businessDate** | [**OffsetDateTime**](OffsetDateTime.md) | The business date of the item&#39;s call, which a transaction for a line trades on. | [optional] [default to OffsetDateTime]
**marginAccount** | **String** | The code of the custodian account the item names for collateral we post, which a recall moves assets out of and a delivery moves them into. Null when the item names none. | [optional] [default to String]
**baseCurrency** | **String** | The agreement&#39;s base currency, which every amount is in. | [default to String]
**substitutedValue** | **java.math.BigDecimal** | The collateral value taken back, which the delivery replaces. Filterable. | [default to java.math.BigDecimal]
**carryBeforePerDay** | **java.math.BigDecimal** | What the collateral posted under the item costs the fund a day before the swap, in the base currency. Filterable. | [default to java.math.BigDecimal]
**carryAfterPerDay** | **java.math.BigDecimal** | What the collateral posted under the item costs a day after the swap, in the base currency. Filterable. | [default to java.math.BigDecimal]
**savingPerDay** | **java.math.BigDecimal** | What the swap saves a day: the carry before less the carry after. Zero when there is no swap. Filterable. | [default to java.math.BigDecimal]
**recall** | [**List&lt;CollateralAllocationLine&gt;**](CollateralAllocationLine.md) | The posted assets to take back from the margin account, dearest first. | [default to List<CollateralAllocationLine>]
**deliver** | [**List&lt;CollateralAllocationLine&gt;**](CollateralAllocationLine.md) | The free assets to post in their place, cheapest first. Together they cover at least the value recalled. | [default to List<CollateralAllocationLine>]
**postedExcluded** | [**List&lt;CollateralAllocationLine&gt;**](CollateralAllocationLine.md) | Posted assets the swap could not consider, each with the constraint it failed. | [default to List<CollateralAllocationLine>]

```java
import com.finbourne.lusid.model.CollateralSubstitution;
import java.util.*;
import java.lang.System;
import java.net.URI;

String RunId = "example RunId";
String Outcome = "example Outcome";
String InventorySource = "example InventorySource";
OffsetDateTime AsAt = OffsetDateTime.now();
ResourceId AgreementId = new ResourceId();
@jakarta.annotation.Nullable String Item = "example Item";
CounterpartyIdentifier Counterparty = new CounterpartyIdentifier();
@jakarta.annotation.Nullable OffsetDateTime BusinessDate = OffsetDateTime.now();
@jakarta.annotation.Nullable String MarginAccount = "example MarginAccount";
String BaseCurrency = "example BaseCurrency";
java.math.BigDecimal SubstitutedValue = new java.math.BigDecimal("100.00");
java.math.BigDecimal CarryBeforePerDay = new java.math.BigDecimal("100.00");
java.math.BigDecimal CarryAfterPerDay = new java.math.BigDecimal("100.00");
java.math.BigDecimal SavingPerDay = new java.math.BigDecimal("100.00");
List<CollateralAllocationLine> Recall = new List<CollateralAllocationLine>();
List<CollateralAllocationLine> Deliver = new List<CollateralAllocationLine>();
List<CollateralAllocationLine> PostedExcluded = new List<CollateralAllocationLine>();


CollateralSubstitution collateralSubstitutionInstance = new CollateralSubstitution()
    .RunId(RunId)
    .Outcome(Outcome)
    .InventorySource(InventorySource)
    .AsAt(AsAt)
    .AgreementId(AgreementId)
    .Item(Item)
    .Counterparty(Counterparty)
    .BusinessDate(BusinessDate)
    .MarginAccount(MarginAccount)
    .BaseCurrency(BaseCurrency)
    .SubstitutedValue(SubstitutedValue)
    .CarryBeforePerDay(CarryBeforePerDay)
    .CarryAfterPerDay(CarryAfterPerDay)
    .SavingPerDay(SavingPerDay)
    .Recall(Recall)
    .Deliver(Deliver)
    .PostedExcluded(PostedExcluded);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
