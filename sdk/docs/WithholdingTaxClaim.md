# com.finbourne.lusid.model.WithholdingTaxClaim

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**claimId** | **String** | The id of the claim: the id of the dividend transaction that created it. A dividend with more than one reclaim leg has one claim for each sub-holding key. | [default to String]
**portfolioId** | [**ResourceId**](ResourceId.md) |  | [default to ResourceId]
**fundId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**lusidInstrumentId** | **String** | The LUSID instrument id of the instrument that paid the dividend. | [default to String]
**subHoldingKeys** | [**Map&lt;String, PerpetualProperty&gt;**](PerpetualProperty.md) | The sub-holding keys of the claim. | [optional] [default to Map<String, PerpetualProperty>]
**currency** | **String** | The currency of the claim. | [default to String]
**claimAmount** | **java.math.BigDecimal** | The amount of tax to reclaim, in the claim currency. | [default to java.math.BigDecimal]
**baseCurrency** | **String** | The base currency of the portfolio. | [default to String]
**baseAmountAtCreation** | **java.math.BigDecimal** | The claim amount in the base currency, at the exchange rate of the dividend&#39;s trade date. Null when the dividend recorded no rate. | [optional] [default to java.math.BigDecimal]
**baseOutstandingAtCreation** | **java.math.BigDecimal** | The amount still owed in the base currency, at the exchange rate of the dividend&#39;s trade date. Null when the dividend recorded no rate. | [optional] [default to java.math.BigDecimal]
**tradeDate** | [**OffsetDateTime**](OffsetDateTime.md) | The trade date of the dividend that created the claim. | [default to OffsetDateTime]
**payDate** | [**OffsetDateTime**](OffsetDateTime.md) | The datetime at which the claim falls due: the contractual settlement date of its reclaim leg. | [default to OffsetDateTime]
**status** | **String** | The status of the claim. Available values: Open, PartiallyReceived, FullyReceived, WrittenOff. | [default to String]
**received** | **java.math.BigDecimal** | The amount received in cash, in the claim currency. | [default to java.math.BigDecimal]
**writtenOff** | **java.math.BigDecimal** | The amount written off, in the claim currency. | [default to java.math.BigDecimal]
**outstanding** | **java.math.BigDecimal** | The amount still owed, in the claim currency. | [default to java.math.BigDecimal]
**ageInDays** | **Integer** | The age of the claim in whole days, from its pay date to the effective datetime of the query. It is negative before the pay date. | [default to Integer]
**instructionIds** | **List&lt;String&gt;** | The ids of the settlement instructions that settled or wrote off the claim, in settlement date order. | [default to List<String>]
**correctedUpBy** | **java.math.BigDecimal** | The amount by which a correction raised the claim after a write-off that states the claim amount at booking, in the claim currency. Null when no such write-off shows a rise that the claim still owes. | [optional] [default to java.math.BigDecimal]
**held** | **java.math.BigDecimal** | The cash that the claim holds beyond its amount, in the claim currency, with the sign of the claim amount. Zero when it holds none. | [optional] [default to java.math.BigDecimal]
**overreceivedBy** | **java.math.BigDecimal** | The part of the held cash that a correction caused, in the claim currency, with the sign of the claim amount: the amount by which the claim is now below the claim amount at booking that a receipt states, up to the held cash. It has no value when no correction caused held cash. | [optional] [default to java.math.BigDecimal]
**windfall** | **java.math.BigDecimal** | The held cash that confirmations took as windfall, in the claim currency, with the sign of the claim amount. Zero when none is confirmed. | [optional] [default to java.math.BigDecimal]
**taxMarket** | **String** | The tax market of the claim: the country of the instrument that paid the dividend, as the withholding tax calculation read it. Null when it read none. | [optional] [default to String]
**deadline** | [**OffsetDateTime**](OffsetDateTime.md) | The last day on which the claim is in time, at midnight UTC: the claim is in time for the whole of that UTC day. It comes from the claim deadline dataset of the withholding tax configuration of the portfolio, or of its fund when the portfolio has no withholding tax parameters of its own. Null when that configuration names no claim deadline dataset, or when no deadline applies to the claim. | [optional] [default to OffsetDateTime]
**noDeadlineReason** | **String** | Why a claim that still owes money has no deadline although its portfolio has a claim deadline dataset: NoDeadlineRow when no claim deadline was in force on the pay date for the tax market of the claim, or NoTaxMarket when the claim has no tax market. The rows of one claim id owe money together, so a row can show a reason when another row of its claim owes. Null for any other claim. Available values: NoDeadlineRow, NoTaxMarket. | [optional] [default to String]
**flags** | **List&lt;String&gt;** | The reasons to look at the claim at the effective datetime of the list, in a fixed order: Expired when the claim still owes money after its deadline, NoDeadline when the claim still owes money and no claim deadline applies to it, CashHeld when a part of the claim holds cash beyond its amount, also when another part still owes money, Overreceived when a correction caused held cash, and CorrectedUp when a correction raised the claim after a write-off. A flag is for the whole claim, so every part of one dividend&#39;s claim shows the same flags. Empty when the claim has none. Available values: Expired, NoDeadline, CashHeld, Overreceived, CorrectedUp. | [optional] [default to List<String>]

```java
import com.finbourne.lusid.model.WithholdingTaxClaim;
import java.util.*;
import java.lang.System;
import java.net.URI;

String ClaimId = "example ClaimId";
ResourceId PortfolioId = new ResourceId();
ResourceId FundId = new ResourceId();
String LusidInstrumentId = "example LusidInstrumentId";
@jakarta.annotation.Nullable Map<String, PerpetualProperty> SubHoldingKeys = new Map<String, PerpetualProperty>();
String Currency = "example Currency";
java.math.BigDecimal ClaimAmount = new java.math.BigDecimal("100.00");
String BaseCurrency = "example BaseCurrency";
@jakarta.annotation.Nullable java.math.BigDecimal BaseAmountAtCreation = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable java.math.BigDecimal BaseOutstandingAtCreation = new java.math.BigDecimal("100.00");
OffsetDateTime TradeDate = OffsetDateTime.now();
OffsetDateTime PayDate = OffsetDateTime.now();
String Status = "example Status";
java.math.BigDecimal Received = new java.math.BigDecimal("100.00");
java.math.BigDecimal WrittenOff = new java.math.BigDecimal("100.00");
java.math.BigDecimal Outstanding = new java.math.BigDecimal("100.00");
Integer AgeInDays = new Integer("100.00");
List<String> InstructionIds = new List<String>();
@jakarta.annotation.Nullable java.math.BigDecimal CorrectedUpBy = new java.math.BigDecimal("100.00");
java.math.BigDecimal Held = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable java.math.BigDecimal OverreceivedBy = new java.math.BigDecimal("100.00");
java.math.BigDecimal Windfall = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable String TaxMarket = "example TaxMarket";
@jakarta.annotation.Nullable OffsetDateTime Deadline = OffsetDateTime.now();
@jakarta.annotation.Nullable String NoDeadlineReason = "example NoDeadlineReason";
@jakarta.annotation.Nullable List<String> Flags = new List<String>();


WithholdingTaxClaim withholdingTaxClaimInstance = new WithholdingTaxClaim()
    .ClaimId(ClaimId)
    .PortfolioId(PortfolioId)
    .FundId(FundId)
    .LusidInstrumentId(LusidInstrumentId)
    .SubHoldingKeys(SubHoldingKeys)
    .Currency(Currency)
    .ClaimAmount(ClaimAmount)
    .BaseCurrency(BaseCurrency)
    .BaseAmountAtCreation(BaseAmountAtCreation)
    .BaseOutstandingAtCreation(BaseOutstandingAtCreation)
    .TradeDate(TradeDate)
    .PayDate(PayDate)
    .Status(Status)
    .Received(Received)
    .WrittenOff(WrittenOff)
    .Outstanding(Outstanding)
    .AgeInDays(AgeInDays)
    .InstructionIds(InstructionIds)
    .CorrectedUpBy(CorrectedUpBy)
    .Held(Held)
    .OverreceivedBy(OverreceivedBy)
    .Windfall(Windfall)
    .TaxMarket(TaxMarket)
    .Deadline(Deadline)
    .NoDeadlineReason(NoDeadlineReason)
    .Flags(Flags);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
